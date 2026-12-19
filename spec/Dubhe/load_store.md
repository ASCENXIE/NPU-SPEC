# Load / Store 数据搬运与压缩

**来源**　`Dubhe/doc/spec/load_store/` 下的 `load_store.docx`（V0.1，2021-07-27）、`load_regfile.xlsx`（Sheet1，79 行）和 `store_regfile.xlsx`（Sheet1，57 行）。图 1–9 沿用设计文档的编号。本文按文档和表格整理，尚未核对 RTL。

## 1. 数据流和完成条件

每个 AI Core 各有一个 Load 和一个 Store。数据通路在 AXI 与 Tile Bus 之间搬运数据，每拍 512 bit，即 64 B。

![Load 与 Store 在 Core 中的位置](assets/load_store/01-system.png)

**图 1　Core 内的逻辑连接。** 左侧 Load 从 DDR 或片上存储读取数据，经 Tile0 侧接入 Router，送往目标 Tile。右侧 Store 接收从 Tile3 侧送来的命令和数据，写入 AXI，再向相应 Tile 返回完成信息。图中标注的是逻辑连接，物理 Lane 见 [InnerBus](innerbus.md)。

| 阶段 | 触发条件 | 对后续操作的含义 |
| --- | --- | --- |
| Load 单元接收指令 | RISC-V 下发 Load，`tile_mask = 4'b0001` | Tile0 执行，其他 Tile 执行 NOP。执行掩码与数据分发掩码分开 |
| Load 单元结束 | `load_done` 脉冲将 `Load_Ready` 置 1 | 可接收下一条 Load，目的地址仍可能有数据未写入 |
| 目标 Tile 收齐 | 该 Tile 接收量达到指令指定的本地总量 | 置本地 Load 完成位，执行 `Sync Load` 后清除 |
| Store 结束 | DMA 末笔数据到达 Store，AXI 写入并收到相应写响应 | 根据 Tile ID 将完成信息返回源 Tile，不能仅凭 `WLAST` 判定完成 |

**Tile 间同步。** 编译器在存在数据依赖的指令前插入 Sync。以 Tile3 拼接四路数据为例，Tile0–2 分别发送一段，Tile3 再做一次本地复制。接收端按 DMA ID 和 `last` 置对应完成位，`Sync DMA0 DMA1 DMA2 DMA3` 等四位都置位后返回。若多个 Tile 写同一目标地址，Sync 无法确定最终覆盖次序，软件应避免这种冲突。

**共享 Store。** DMA 从 Local Memory 取数据，经 Router 送到 Store。多个 Tile 同时请求写 DDR 时，文档给出 1 位寄存器锁和轮询仲裁，一次服务一个 DMA 的 Store 指令。Store 可缓存来自不同 Tile 的命令，按顺序解析。命令来自 Tile Bus。

## 2. 压缩数据格式

非压缩模式支持三维连续搬运、抽取和拼接。压缩或解压模式仅支持一维连续数据。原文引用 ShapeShifter 的方法，利用激活值中的零和可变位宽减少传输量。

![压缩包的非零掩码、精度和数据](assets/load_store/02-packet.png)

**图 2　单个压缩包。** 位 0–15 为 Zero Mask Vector，第 n 位为 1 表示第 n 个数非零。位 16–18 为 Precision，编码值为 n 时，每个非零值占 n+1 位。后面依次存放非零值。按图推算，若有 k 个非零值，包内字段共占 `19 + k × (n + 1)` 位，未计额外对齐。

![低位组长度和四个压缩包的排列](assets/load_store/03-group.png)

**图 3　四包一组。** 图中右侧为低位，低 10 位记录 Group Length，向高位依次为 Data0 到 Data3。四个压缩包对应解压后的 64 B。Group Length 描述单组，整次传输另有一个长度字。

| 相对位置（按 64 B 编址） | 压缩 Store | 解压 Load |
| --- | --- | --- |
| 偏移 0 | 数据写完后单独回写总长度，写状态机章节给出的编码为数据拍数减 1 | 首先读取 512 bit 长度字，确定后续请求量 |
| 偏移 1 起 | 顺序写入压缩数据 | 连续读入压缩数据并解压 |

## 3. Load

![Load 命令、读请求、读响应与解压旁路](assets/load_store/04-load.png)

**图 4　Load 数据流。** `go` 启动后，Cmd Regs 向读请求单元和 Tile Bus 命令单元提供参数。AXI 返回的数据进入缓存，选择直接转发或解压，再与 Tile Bus 命令一同发出。图中 Data Buffer 标为 `16*512?`，容量仍需核实。

![AXI 读请求状态机](assets/load_store/05-load-fsm.png)

**图 5　读请求状态机。** S0 等待启动。解压时先经 S1 发出长度读请求，S2 等待读响应。普通读直接进入 S3。S3 发起首段请求，保证 burst 不跨 4 KiB 边界。S4 处理后续整段和尾段，按剩余量与维度结束标志循环。S5 等最后一次读地址握手后回到 S0。地址通道结束与目的 Tile 收齐数据是两个独立事件。

![解压流水线、组指针与输出缓存](assets/load_store/06-decoder.png)

**图 6　解压流水线。** 输入 `din_buf` 为 4 × 512 bit，按 `group_rptr` 取组，经临时数据、解压逻辑和选择器写入输出缓存。右侧 `tx_ready` 与 `dout_valid` 控制发送。原文给出每组 8 拍延迟，8 组硬件流水工作，供数充足且下游无反压时，目标吞吐量为每拍 64 B 原始数据。

### 3.1 分发和复制

- 单 Tile 写 CIM 时，先按同一地址依次写四个 macro，再递增地址。目的地为 CIM 或 LUT 时，仅目的第一维有效。
- 两个或四个 Tile 广播时，同一数据写入各目标的相同位置。按 W 方向将四段不同数据分布到四个 Tile 的例子需要四条 Load。
- 对于 `3×3×128` 卷积核，原文举例用两个 macro 存一份，每 Tile 复制两份，再广播至四个 Tile，共占 16 个 macro。

### 3.2 Load 命令字段

| 字段 | 文档位宽 | 含义 |
| --- | --- | --- |
| `tile_mask`、`decomp` | 4、1 | 执行 Tile 掩码、解压使能 |
| `tile_copy`、`cim_copy` | 各 4 | 逐位选择 Tile3–0 和 Tile 内 macro3–0，置 1 表示写入 |
| `src_addr`、`dst_addr` | 32、17 | 源和目的起始地址，单位 64 B |
| `dst_type` | 2 | 0 为 Local Memory，1 为 CIM，2 为 NL 查找表，3 为 Tensor Pattern Buffer |
| `src_d0_m1`、`dst_d0_m1` | 各 16 | 第一维长度减 1，单位 64 B，最大 4 MiB |
| `src_d1_m1`、`src_d2_m1`、`dst_d1_m1`、`dst_d2_m1` | 各 12 | 第二维、第三维长度减 1 |
| `src_s1`、`src_s2` | 17、24 | 源相邻行、相邻组起始地址之差，单位 64 B |
| `dst_s1`、`dst_s2` | 各 17 | 目的相邻行、相邻组起始地址之差 |

## 4. Store

![Store 的命令、数据与写响应通道](assets/load_store/07-store.png)

**图 7　Store 数据流。** 上方 Cmd Buffer 和 Cmd Parser 产生写地址请求。下方 Tile Bus 数据通过压缩或旁路进入 Data Buffer，再发送 WDATA。中间 Resp 将解析出的来源与 BRESP 对应，向相关 Tile 返回 Done。

![非压缩 Store 地址状态机](assets/load_store/08-store-normal.png)

**图 8　非压缩写。** 从 S0 进入 S1 发首段，S2 处理后续段和尾段。AWLEN FIFO 保存每次写地址请求的长度，供数据通道生成 WLAST。FIFO 接近满时，S4 和 S5 分别等待普通请求和最后请求所需的空间。S3 完成最后的写地址握手。每段仍受 4 KiB 边界限制。

![压缩 Store 地址状态机和长度回写](assets/load_store/09-store-compressed.png)

**图 9　压缩写。** S6 检查缓存，S7 发数据写请求。通常积累 8 拍即 512 B 后发出一次请求。若距 4 KiB 边界不足 8 拍，先写到边界，余量与后续数据合并。压缩结束时排空不足一批的尾数，S8 和 S9 单独请求并写回偏移 0 的总长度。

例如当前数据地址为 `0x1F00`，到 `0x2000` 仅剩 256 B。已缓存的 8 拍中先发 4 拍，剩余 4 拍从下一页起始地址继续安排。此例按原文边界规则推算。

### 4.1 Store 命令字段

| 字段 | 文档位宽 | 含义 |
| --- | --- | --- |
| `comp`、`last` | 各 1 | 压缩使能、末笔标志。后者在不带帧格式传输时有效 |
| `dst_addr` | 32 | 写起始地址，单位 64 B |
| `dst_d0_m1`、`dst_d1_m1`、`dst_d2_m1` | 16、12、12 | 三维长度分别减 1，第一维以 64 B 为单位，最大 4 MiB |
| `dst_s1`、`dst_s2` | 17、24 | 相邻行、相邻组的起始地址之差 |

Store 支持帧格式。压缩模式仅使用第一维目的参数，非压缩模式可使用三维参数。

## 5. 接口速查

方向以 Load 或 Store 为参照。括号内为位宽，未标宽度的信号均为 1 位。下表按 Word 接口表整理，信号名与图中的简写可能不同。

| 模块与通道 | 输入 | 输出 |
| --- | --- | --- |
| Load 控制 | `load_go`、`core_id(2)`、`command(256)` | `load_done`、`error`、`error_type(8)` |
| Load AXI AR | `arready` | `arid(5)`、`araddr(40)`、`arlen(8)`、`arsize(3)`、`arburst(2)`、`arlock`、`arcache(4)`、`arprot(3)`、`arvalid` |
| Load AXI R | `rid(5)`、`rdata(512)`、`rresp(2)`、`rlast`、`rvalid` | `rready` |
| Load Tile Bus | `lane_tx_tready` | `lane_tx_tvalid`、`lane_tx_tlast`、`lane_tx_tdata(512)`、`lane_tx_ttype(4)`、`lane_tx_tid(17)`、`lane_tx_tuser(40)` |
| Store 控制 | `store_go`、`command(256)`、`core_id(2)` | `store_done`、`error`、`error_type(8)` |
| Store AXI AW | `awready` | `awid(5)`、`awaddr(40)`、`awlen(8)`、`awsize(3)`、`awburst(2)`、`awlock`、`awcache(4)`、`awprot(3)`、`awvalid` |
| Store AXI W | `wready` | `wdata(512)`、`wstrb(64)`、`wlast`、`wvalid` |
| Store AXI B | `bid(5)`、`bresp(2)`、`bvalid` | `bready` |
| Store Tile Bus | `lane_rx_tvalid`、`lane_rx_tlast`、`lane_rx_tdata(512)`、`lane_rx_ttype(4)`、`lane_rx_tuser(40)` | `lane_rx_tready` |

原文要求 `arlock`、`arcache`、`arprot`、`awcache` 和 `awprot` 置零，`wstrb` 的 64 位全部置 1。`lane_tx_tid[15:0]` 每位对应一个目标 Tile，位 16 对应 Store。接收端通过 `lane_tx_ttype` 识别 Load 完成，发送和接收的 `tuser` 字段分别引用 DMA 和 Vector 的定义。

## 6. 调试寄存器

两份工作表均为 32 位寄存器，表中偏移单位为字节。除明确标出复位为 1 的字段外，有效字段均复位为 0。未列位为保留位。`cmd` 系列均为 RO，供观察命令，不能通过写这些地址启动传输。

| 模块 | 地址窗口 | 寄存器数 | 有效字段数 | 字段后门路径前缀 |
| --- | --- | ---: | ---: | --- |
| `load_regfile` | `0x00004000–0x000040FF` | 23 | 52 | `tb_top.u_core_top.u_load.u_load_regfile.` |
| `store_regfile` | `0x00005000–0x000050FF` | 15 | 41 | `tb_top.u_core_top.u_store.u_store_core.u_store_regfile.` |

两表的前 3 个寄存器均按位对应。Load 的位 0–2 分别指向组长度、读响应和命令冲突错误。Store 的位 0–2 分别指向冲突、`tpacket` 和写响应错误。WC 沿用表中记法，写清有效值和屏蔽极性需另核对。后门信号按表中前缀拼接，例如 Load 的组长度错误为 `i_error_info_group_len_error[0:0]`，Store 的写响应清除信号为 `o_error_clr_bresp_error_clr[0:0]`。

### 6.1 Load 寄存器

| 偏移 | 寄存器 | 访问 | 字段与位段 | 说明 |
| --- | --- | --- | --- | --- |
| 0x00 | error_info | RO | `group_len_error[0]`、`rresp_error[1]`、`cmd_conflict_error[2]` | 错误状态 |
| 0x04 | error_mask | RW | `group_len_error_mask[0]`、`rresp_error_mask[1]`、`cmd_conflict_error_mask[2]` | 对应屏蔽 |
| 0x08 | error_clr | WC | `group_len_error_clr[0]`、`rresp_error_clr[1]`、`cmd_conflict_error_clr[2]` | 对应清除 |
| 0x0C | cmd0 | RO | `dec[0]`、`tile_mask[4:1]`、`tile_copy[8:5]`、`cim_copy[12:9]`、`dst_type[14:13]` | 模式与分发 |
| 0x10 | cmd1 | RO | `src_addr[31:0]` | 源地址 |
| 0x14 | cmd2 | RO | `dst_addr[16:0]` | 目的地址 |
| 0x18 | cmd3 | RO | `dst_d0_m1[15:0]`、`src_d2_m1[27:16]` | 维度 |
| 0x1C | cmd4 | RO | `src_s1[11:0]`、`dst_s1[28:12]` | 行跨度 |
| 0x20 | cmd5 | RO | `src_s2[23:0]` | 源组跨度 |
| 0x24 | cmd6 | RO | `src_d0_m1[16:0]`、`src_d1_m1[28:17]` | 源维度 |
| 0x28 | cmd7 | RO | `dst_d1_m1[11:0]`、`dst_d2_m1[23:12]` | 目的维度 |
| 0x2C | cmd8 | RO | `dst_s2[16:0]` | 目的组跨度 |
| 0x30 | lb_ptr | RO | `lb_rptr[4:0]`、`lb_wptr[9:5]` | 读写指针 |
| 0x34 | src_cnt0 | RO | `src_d0_left[16:0]` | 源第一维剩余量 |
| 0x38 | src_cnt1 | RO | `cnt_src_d1[11:0]`、`cnt_src_d2[23:12]` | 源计数 |
| 0x3C | dst_cnt0 | RO | `cnt_dst_d0[15:0]` | 目的第一维计数 |
| 0x40 | dst_cnt1 | RO | `cnt_dst_d1[11:0]`、`cnt_dst_d2[23:12]` | 目的其余维度计数 |
| 0x44 | ctrl | RO | `st_req[2:0]`、`load_done[3]`、`dout_full[4]`、`dout_empty[5]`、`last_req_d0[6]` | `dout_empty` 复位为 1 |
| 0x48 | decomp_status0 | RO | `din_rptr[11:0]`、`din_wptr[14:12]`、`decomp_data_valid[22:15]`、`cnt_group[26:23]`、`decomp_valid_cnt[30:27]`、`last_dst[31]` | 解压输入和有效状态 |
| 0x4C | decomp_status1 | RO | `group_valid[7:0]`、`cnt_dst_d0[23:8]` | 组有效及目的计数 |
| 0x50 | decomp_status2 | RO | `cnt_dst_d1[11:0]`、`cnt_dst_d2[23:12]` | 解压目的计数 |
| 0x54 | decomp_status3 | RO | `group_len[9:0]` | 组长度 |
| 0x58 | debug0 | RO | `group_len_debug[9:0]`、`rresp_debug[11:10]` | 组长度及读响应 |

### 6.2 Store 寄存器

| 偏移 | 寄存器 | 访问 | 字段与位段 | 说明 |
| --- | --- | --- | --- | --- |
| 0x00 | error_info | RO | `conflict_error[0]`、`tpacket_error[1]`、`bresp_error[2]` | 错误状态 |
| 0x04 | error_mask | RW | `conflict_error_mask[0]`、`tpacket_error_mask[1]`、`bresp_error_mask[2]` | 对应屏蔽 |
| 0x08 | error_clr | WC | `conflict_error_clr[0]`、`tpacket_error_clr[1]`、`bresp_error_clr[2]` | 对应清除 |
| 0x0C | cmd0 | RO | `src_core_id[1:0]`、`src_tile_id[3:2]`、`comp_flag[4]`、`dst_d1_m1[16:5]`、`dst_d2_m1[28:17]` | 来源、压缩和维度 |
| 0x10 | cmd1 | RO | `dst_addr[31:0]` | 写地址 |
| 0x14 | cmd2 | RO | `dst_d0_m1[15:0]`、`dst_s1[27:16]` | 第一维和行跨度 |
| 0x18 | cmd3 | RO | `dst_s2[23:0]` | 组跨度 |
| 0x1C | store_buf | RO | `st_req[3:0]`、`store_done[4]`、`st_buf_full[5]`、`st_buf_afull[6]`、`st_buf_empty[7]`、`st_buf_rptr_8[9:8]`、`st_buf_wptr_8[11:10]`、`store_buf_hempty[12]`、`st_buf_rptr[17:13]`、`st_buf_wptr[22:18]` | `st_buf_empty` 和 `store_buf_hempty` 复位为 1 |
| 0x20 | awlen_fifo | RO | `awlen_fifo_rptr[3:0]`、`awlen_fifo_wptr[7:4]`、`awlen_fifo_full[8]`、`awlen_fifo_empty[9]`、`awlen_fifo_aempty[10]` | 仅 `awlen_fifo_empty` 复位为 1 |
| 0x24 | counter0 | RO | `cnt_aw_vr[31:0]` | 写地址计数 |
| 0x28 | counter1 | RO | `cnt_wd_vr[31:0]` | 写数据计数 |
| 0x2C | counter2 | RO | `cnt_lane_vr[31:0]` | Lane 计数 |
| 0x30 | counter3 | RO | `cnt_brsp[31:0]` | 写响应计数 |
| 0x34 | dout_buf | RO | `dout_wptr[10:0]`、`dout_r_full[11]`、`last_trans[12]` | 输出缓存 |
| 0x38 | debug0 | RO | `bresp_debug[1:0]` | 写响应 |

## 7. 文档差异和验证重点

### 7.1 同名字段位宽

| 字段 | Word 命令表 | Excel 观测位段 | 待核对内容 |
| --- | ---: | --- | --- |
| Load `src_d0_m1` | 16 位 | `cmd6[16:0]`，17 位 | 命令解码后是否扩展 |
| Load `src_s1` | 17 位 | `cmd4[11:0]`，12 位 | 观测值是否截短 |
| Store `dst_s1` | 17 位 | `cmd2[27:16]`，12 位 | 观测值是否截短 |

两份命令表仅列字段宽度，未给出完整的 256 位打包位置。调试寄存器中的字段位置不能用来推导指令编码。Store 接口表列有 `store_go` 和 `command`，正文和图 7 则描述由 Tile Bus 传入命令，需核对实际端口和封装层次。

### 7.2 建议检查场景

1. **压缩回读。** 分别用全零、单个非零、全部非零的组测试掩码和精度。以一拍及多拍压缩结果检查 Store 写回的长度是否为拍数减 1，以及 Load 是否正确还原拍数。原文未明确写出 Load 的换算公式。
2. **跨页与尾拍。** 检查离边界剩余 1、7、8、9 拍时的地址请求及 WLAST。特别核对压缩尾数不足 8 拍且跨页时的拆分，以及最终长度回写顺序。
3. **阻塞与完成。** 拉低 Tile Bus ready 或延后 AXI 写响应，分别观察 `load_done`、本地完成位、Store 数据计数和响应计数。图 9 中 S6 的两条转移条件都含 `comp_last && store_buf_empty`，需核对空缓存收尾时的优先级。
4. **错误与复位。** Word 的 Load/Store 错误定义、时钟及复位、PPA 估计只有标题。工作表能确定寄存器位段和字段复位值，无法确定 `error_type[7:0]` 编码、复位时序、时钟频率或面积功耗。

![设计原文中的厂商标识](assets/load_store/10-logo.png)

原文第 10 个图像对象为厂商标识，保留供来源核对。
