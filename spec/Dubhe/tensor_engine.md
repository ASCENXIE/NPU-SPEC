# 5.2 Tensor Engine 卷积计算单元（te_top）

每个 Tile 例化一个 `te_top`，每个 TE 驱动四个 `macro_group`。一个 [Core](core_top.md) 内共有四个 TE、十六个宏组。四个 Tile 分别预取本地 SM 数据，交换特征并同步推进窗口。各宏组产生的部分和经 Core 内的 `te_ps_interconnect` 归并，目标 Tile 完成偏置、量化、激活和写回。

本节对应 [NPU 子系统详细设计方案第五章](../NPU子系统详细设计方案.md#sec-5)。端口和时序以 `Dubhe/design/rtl/tensor/te_top.v` 及 `tile_top/tile_top.v` 中的 `u_te_sys` 为准。文中区分三类完成事件，分别是装载包到达、卷积命令完成和 SM 结果写入。

```mermaid
flowchart LR
    rv["Tile RVS"] -->|"252 位命令"| cmd["te_conv_cmd"]
    cmd --> gen["fin_addr_gen"]
    gen -->|"读地址和使能"| sm["本 Tile SM"]
    sm -->|"512 位读返回"| q["数据 FIFO 和元数据 FIFO"]
    gen -->|"边界和分发信息"| q
    ib["InnerBus"] -->|"Lane 0～3"| wt["te_wt_rcv"]
    ib -->|"Lane 0"| pt["te_pt_rcv"]
    q --> fm["te_fm_conv 行缓冲和窗口控制"]
    pt --> fm
    cmd --> fm
    fm <-->|"Lane 1/2 特征"| ib
    peers["其余三个 Tile"] <-->|"启动和行同步"| sync["te_top 同步逻辑"]
    sync <--> fm
    fm --> mg["宏组 0～3"]
    wt -->|"权重"| mg
    mg --> tx["te_psbus_tx"]
    tx -->|"4 路 72 位"| ps["Core 部分和互连"]
    ps -->|"两组各 4 路 80 位"| rx["te_psbus_rx 和量化单元"]
    wt -->|"移位和偏置"| rx
    rx -->|"两路 256 位"| sm
    fm -->|"cmd_done_pulse"| rv
    apb["Tile APB"] --> reg["te_regfile / 温度传感器"]
    cmd -.-> reg
    fm -.-> reg
```

**图 5.2-1　单个 Tile 的 TE 与相邻模块。** 实线表示命令、同步或数据通路，虚线表示调试观测。左侧装载与运行时的特征交换共用 [InnerBus](innerbus.md)，部分和走专用互连。

## 5.2.1 接口与时序

### 启动与使用顺序

1. 保持 `core_id`、`tile_id` 稳定，按 Tile 的复位流程释放计算域 `rstn` 和 APB 域 `prstn`，确认 `clk_te` 已开通。
2. 将输入特征放入各 Tile 的 [本地 SM](mem_subsys.md)。通过 InnerBus 的传输通道（Lane）装入窗口分发规则（pattern）、权重、移位量和偏置。按包来源检查对应的装载完成信号及实际写入位置。
3. 由各 Tile 的 RVS 给出匹配的卷积配置，保持 `cmd` 稳定并将 `cmd_go_pulse` 拉高一拍。TE 没有命令队列握手，当前任务运行期间应避免重发。APB 命令快照用于回读，发令走 RVS 接口。
4. 预取开始后，SM 以 `tile_sm_rvalid` 标记读返回。四个 Tile 都准备好后同步计算，按行交换特征。结果经目标 Tile 的两个写口写回。分别检查 `cmd_done_pulse` 和结果地址的 SM 回读值。

下列端口方向相对一个 `te_top`，位宽按同一行各信号的顺序列出。N、C、T、L 各取 0～3，M 取 1、2，J 取 0、1。表中 `laneN_rx_` 等前缀适用于同行列出的全部后缀。

### 时钟、身份与命令

| 信号名称 | 说明 | 位宽（bit） | 方向 | 时序及连接 |
| --- | --- | --- | --- | --- |
| `clk`、`clk_aon`、`rstn` | 计算时钟、常开时钟、低有效复位 | 各 1 | 入 | `clk_te` 由 `rvs_tensor_clken` 控制，常开时钟接 Tile 时钟，复位接 `per_rstn` |
| `clk_aon_8x` | 倍频时钟 | 1 | 入 | 仅 FPGA 条件编译时引出 |
| `core_id`、`tile_id` | 本地身份 | 各 2 | 入 | 用于路由和配置查表 |
| `cmd_go_pulse`、`cmd` | RVS 发令 | 1、252 | 入 | `clk` 上升沿采样，无命令 ready |
| `cmd_done_pulse`、`kernel_7x7_flag`、`tile_adder_pattern` | 完成、核宽标志、跨 Tile 加法模式 | 1、1、2 | 出 | 完成脉冲接 `rvs_tensor_done`，核宽标志只判断 `kernel_w_m1 == 6` |
| `tile_cross_sync_from_ot0`、`tile_cross_sync_from_ot1`、`tile_cross_sync_from_ot2` | 三个对端的同步输入 | 各 1 | 入 | 启动时识别连续高电平，计算中用于行同步 |
| `tile_cross_sync_to_otx`、`tile_cross_sync_t0213` | 通用同步、7×7 专用同步 | 各 1 | 出 | 后者按 0/2、1/3 配对 |

### InnerBus 与部分和

| 信号名称 | 说明 | 位宽（bit） | 方向 | 时序及连接 |
| --- | --- | --- | --- | --- |
| `laneN_rx_` 的 `tdata`、`ttype`、`tvalid`、`tuser`、`tlast`、`tpacket` | 接收装载包或特征 | 512、4、1、30、1、1 | 入 | 按 Lane 和类型分流 |
| `laneN_rx_tready` | 接收可用 | 1 | 出 | Lane 0 合并权重与 pattern 接收条件，1/2 合并权重与特征条件，3 取权重接收条件 |
| `laneM_tx_` 的 `tdata`、`ttype`、`tvalid`、`tuser`、`tlast`、`tpacket`、`tid` | 发往其他 Tile 的特征 | 512、4、1、30、1、1、17 | 出 | 仅 Lane 1、2 有发送口 |
| `laneM_tx_tready` | 发送下游可用 | 1 | 入 | 有远端目的时参与本地 FIFO 出队 |
| `psbus_txN_` 的 `tdata`、`tid`、`tvalid`、`teop`、`tuser` | 四路部分和发送 | 72、2、1、1、26 | 出 | `tid` 选目标 Tile，无 ready |
| `psbus_rxN_data_from_otJ`、`psbus_rxN_user_from_otJ`、`psbus_rxN_valid_from_otJ` | 八路归并结果 | 80、26、1 | 入 | 每路依 valid 取数，无 ready |

### SM 读写与装载完成

| 信号名称 | 说明 | 位宽（bit） | 方向 | 时序及连接 |
| --- | --- | --- | --- | --- |
| `tile_sm_raddr`、`tile_sm_ren` | 本地读请求 | 17、1 | 出 | 按请求使能记录地址 |
| `tile_sm_rdata`、`tile_sm_rvalid` | 本地读返回 | 512、1 | 入 | 按返回有效记录数据 |
| `tile_sm_waddrJ`、`tile_sm_weJ`、`tile_sm_wdataJ` | 写口 0、1 | 17、4、256 | 出 | 分别接 Tile 的 SM4、SM5 写通路，无写 ready 或响应口 |
| `gm2pb_done`、`gm2wb_done` | GM 来源的 pattern、权重类装载结束 | 各 1 | 出 | Tile 内将两者取或 |
| `sm2wb_coreC_tileT_laneL_done` | SM 来源的装载结束 | 64 × 1 | 出 | 每个源 Core、源 Tile 和接收 Lane 独立返回 |

### 调试与测试

| 信号名称 | 说明 | 位宽（bit） | 方向 | 时序及连接 |
| --- | --- | --- | --- | --- |
| `pclk`、`prstn`、`psel`、`pen`、`pwr`、`paddr`、`pwdata` | APB 控制和写入 | 1、1、1、1、1、32、32 | 入 | 时钟与低有效复位接 `apb_pclk`、`apb_prstn` |
| `prdata`、`intr` | APB 读数据、错误中断 | 32、1 | 出 | 读数据按延迟后的片选返回，中断由常开时钟域产生 |
| `bist_en`、`scan_mode`、`WME6`、`WME5`、`WM6`、`WM5`、`ETC6`、`ETC5` | 测试与宏控制 | 每个 WM 为 2，其余各 1 | 入 | 连接宏测试逻辑 |
| `TEST__RESET_N_CBIST`、`TEST__DFT_CLK`、`TEST__TDR_` 的 `RESET_N_CBIST`、`SEL_CBIST`、`SHIFT_CBIST`、`CAPTURE_CBIST`、`UPDATE_CBIST`、`SIN_CBIST` | CBIST 控制和串入 | 各 1 | 入 | 测试链 |
| `TEST__TDR_SOUT_CBIST` | CBIST 串出 | 1 | 出 | 测试链 |

### 命令时序

设空闲后在 E0 上升沿采到单拍 `cmd_go_pulse`，下表描述各边沿之后可见的值。`go_sampler` 在输入高的每拍采样命令，只对延迟后的上升沿产生一次启动。连续拉高可能改写命令，不能用于排队。

| 边沿 | 可见变化 | 下游动作 |
| --- | --- | --- |
| E0 | `cmd_reg` 捕获命令，第一级 go 置位 | 命令数据须与 go 同拍稳定 |
| E1 | `cmd_reg_en` 即 `conv_start_pulse_pre` 有效 | 准备清除预取数据和元数据队列 |
| E2 | `conv_start_pulse` 有效，查表配置和单双 Lane 选择更新 | 启动地址生成和 `te_fm_conv.cmd_go` |
| 随预取进度变化 | `start_calc` 触发跨 Tile 同步 | 四方就绪后由 `cmd_go_good` 驱动 `te_fm_conv.conv_start_pulse` |

最后两行的启动信号位于不同层级。前者允许预取，后者允许各 Tile 协同计算。两者间隔取决于预取和对端进度。

## 5.2.2 关键数据结构

### 卷积命令

下表按 `te_conv_cmd.v` 中对 `cmd_reg` 的有效赋值列出。`m1` 表示实际数量减一，通道字段按组计。表中未列出的位不据此分配用途，APB 快照只覆盖低 209 位。

| 位段 | 字段 | 解释 |
| --- | --- | --- |
| `[8]`、`[9]` | `feat_in_padding_top`、`feat_in_padding_left` | 上侧、左侧补边使能 |
| `[26:10]`、`[43:27]` | `feat_in_sm_addr`、`feat_out_sm_addr` | 输入、输出 SM 基址，各 17 位 |
| `[47:44]`、`[51:48]` | `kernel_w_m1`、`kernel_h_m1` | 核宽、核高减一 |
| `[62:52]`、`[74:64]`、`[81:76]` | `feat_in_w_m1`、`feat_in_h_m1`、`feat_in_c_num_m1` | 输入宽、高、通道组数减一 |
| `[92:82]`、`[104:94]`、`[111:106]` | `feat_out_w_m1`、`feat_out_h_m1`、`feat_out_c_num_m1` | 输出宽、高、通道组数减一 |
| `[119:112]` | `padding_value` | 补边字节 |
| `[120]`、`[121]`、`[122]` | `sm_layout_convert`、`relu_enable`、`cmd_case2_sram_dslp` | 输出布局翻转、ReLU 使能、case2 SRAM 深睡控制 |
| `[139]`、`[140]` | `feat_in_stride`、`fm_out_precision` | 步幅编码 0/1 对应 1/2，精度编码 0/1 对应 INT8/INT16 |
| `[157:141]`、`[174:158]` | `r_h_stride_addr`、`r_c_stride_addr` | 读行步长、读通道步长 |
| `[191:175]`、`[208:192]` | `w_h_stride_addr`、`w_c_stride_addr` | 写行步长、写通道步长 |

例如 3×3、步幅 2、输入宽 17 且输出为 INT16 时，核宽和核高字段各为 2，输入宽字段为 16，位 139、140 均为 1。检查输入宽高错误时还要看位 63、75，错误检测各多看一位。

### 装载包和目的地址

以下接收分支要求 `tvalid=1`、`tpacket=0`、`tuser[22]=1`。地址取自包头 `tuser`，与 APB 寄存器偏移分开使用。Lane 0 的权重类包接受 `ttype=2` 或 `10`，其余三条 Lane 接受 `2`。

| 内容 | 接收条件 | 地址与落点 |
| --- | --- | --- |
| Pattern | Lane 0，`ttype=12` | `tuser[15:0]` 给出 pattern 地址，数据 512 位 |
| 权重 | 权重类包，`tuser[17+i]` 选中宏组 i | `tuser[9:0]` 为 `0x000～0x23F`，每组 576 个地址，每字 64 个 8 位权重 |
| 组内移位 | 同上 | `0x240` 写选中组的移位配置 |
| 输出移位 | Lane 0 权重类包，`tuser[17]=1` | `0x241/0x242` 写 `shiftall0/1`，量化器按每通道 4 位取值 |
| 输出偏置 | 同上 | `0x243～0x24A` 写八个 bias 字，每通道有符号 16 位 |

只有参与相应宏组选择的 Lane 才能写入。同拍竞争同一组时，组 0、3 按 Lane 3 > 0 选择，组 1 按 3 > 1 > 0，组 2 按 3 > 2 > 0。装载任务应避免同组冲突。输出移位和偏置数据寄存器没有复位初值，首次使用前需装载。

权重接收器按末拍、类型、来源及地址不超过 `0x24A` 等条件生成完成信号，完成判定不检查每组写掩码。`tuser[27:26]` 给出源 Core，`[25:23]` 为 0～3 时指向源 Tile，Lane 0 上的 4 标识 GM。末拍在 E0 登记，E1 可观察对应 done。联调时还应核对实际选中的宏组和写地址。

### 预取队列与特征包

| 结构 | 宽度 × 深度 | 内容和使用方式 |
| --- | --- | --- |
| 地址 FIFO | 19 × 8 | `{valid, outbound, addr[16:0]}`，几乎满阈值为 4 |
| SM 数据 FIFO | 512 × 9 | 存真实读返回或 64 个重复的补边字节 |
| 元数据 FIFO | 44 × 16 | `[43:36]` 为本地 pattern 索引，`[35:28]`、`[27:20]`、`[19:12]`、`[11:4]` 依次为 Tile 0～3 索引，`[3:0]` 为分发掩码 `sm2fb_tid` |
| 结果 FIFO | 每路 277 × 2，共八路 | 高 4 位写使能、中间 17 位地址偏移、低 256 位数据 |

特征发送固定 `ttype=4`、`tpacket=0`、`tlast=0`。将四位分发掩码左移 `4 × core_id` 位形成 17 位 `tid`。`tuser[29]` 为 0，`[28:26]` 依次为目的行 2、1、0，`[25:24]` 为本 Tile 编号。低 24 位从低到高依次放入排除本 Tile 后按编号升序排列的三个 8 位索引。`te_idx2fpat` 将索引展开为 12 位 pattern。例如 Tile 2 发包时，低、中、高三个字节分别属于 Tile 0、1、3。

## 5.2.3 关键信号

| 信号 | 产生条件或含义 | 波形排查要点 |
| --- | --- | --- |
| `stall_cnt` | 真实读或补边发出且未消费时加一，只消费时减一 | 表示已发出而未消费的数量，含在途读，不能用数据 FIFO 占用量直接代替 |
| `start_calc_pre`、`start_calc` | 常规路径在计数到 9 且尚未启动时触发，短任务另有触发路径 | 后者比前者晚一拍 |
| `cmd_go_pulse_long`、`cmd_go_syncing` | 本地拉宽启动通知，记录本地与三个对端就绪 | 检查每个对端是否连续两拍为高 |
| `cmd_go_good`、`tensor_doing` | 四方就绪后寄存启动，下一拍进入计算 | 计算期间才放行对端行同步，done 清除运行标志 |
| `fin_sm_rd_req`、`sm_fifo_rd` | `read_sm_req && lane_tx_fifo_ready` | 数据与元数据同时出队，表达式未另测两队列的 empty |
| `line_shift_all` | 已记录及当拍的四方行就绪位合并后全为 1，或 `stride_line_sync` 有效 | 对端输入需经过运行状态限定，本地使用 `line_fill_done_comb_d1` |
| `cim_fill_full_pls` | 行指针到 `line_buf_depth0123`，且 `line_shift_all` 有效、`up_dummy_lines` 为 0 | 仅有本地填满信号时还需检查对端 |
| `cim_compute_en` | 窗口就绪且至少一个 `cim0_mask～cim3_mask` 有效 | 区分窗口推进与实际计算 |
| `conv_done_status`、`conv_done_status_cnt` | 末轮末行填充完成后置位并计时 | 状态位保持，计数到 63 时才输出单拍完成 |

## 5.2.4 关键算法与数据流

### 1. 配置查表和横向分块

`te_conv_cmd` 用 `{tile_id, kernel_w_m1, feat_in_c_num_m1, feat_out_c_num_m1}` 查表，得到各宏组的输出点和通道基值、每轮输出点步长 `macro_out_p_step`、循环上限、两级加法模式及接收使能。下文把一轮横向输出点计算称为一个 brush。步长 P 取 1、2、4、8、16 时，末轮编号为 `ceil(Wout / P) - 1`。这一项与卷积采样步幅 S 分开计算。

例如 Tile 0 的 7×7、64 输入通道、64 输出通道表项中，两个通道组减一字段均为 0，P 为 2，`h_brush_loop_max` 为 8，宏组加法模式为 `11`，Tile 加法模式为 `01`，接收使能为 `0x11`。若输出宽为 17，则需要 9 轮，末轮编号为 8。主配置表的 `default` 分支没有赋值，未命中时可能沿用前次配置。核尺寸错误位为零仍须核对完整表项。

### 2. 补边和 SM 地址

设实际核宽、高为 Kw、Kh，输入高为 Hin，输出高为 Hout。`padding_top_num` 在上补边开启时取 `floor((Kw - 1) / 2)`，关闭时取 0。这里 RTL 使用核宽。`padding_bottom_num` 取 `(Hout - 1) × S + Kh - Hin - padding_top_num` 的低 4 位，`feat_in_h_real_m1` 为 `(Hout - 1) × S + Kh - 1`。例如 3×3、步幅 2、输入高 5、输出高 3，开启上补边时上下各补一行，末行计数为 6。

`addr_translator` 接收行 h、列 w、通道组 c、基址 B、行步长 Hs 和通道步长 Cs。C 为该模块输入 `c_num_m1 + 1`。当 `c_num_m1 < 3` 时默认按 W 拆分，否则按 C 拆分。读路径固定默认布局，写路径可由 `sm_layout_convert` 翻转选择。命令的通道组减一字段为 6 位，地址转换器对应输入为 5 位，复算地址时应采用转换器端的实际值。

| 布局 | 地址计算，结果取低 17 位 |
| --- | --- |
| W 拆分 | `B + h × Hs + (w mod 4) + 4 × c + floor(w / 16) × 4 × C` |
| C 拆分 | `B + h × Hs + w + floor(c / 4) × Cs` |

例如 W 拆分下取 B = `0x100`、Hs = 32、C = 2、h = 1、c = 1，w 从 15 变到 16 时地址从 `0x127` 变到 `0x12C`。列号的位 3、2 没有直接进入这一地址和。`idx_valid` 有效的上升沿登记分项，下一上升沿登记求和结果及有效标记。写路径先按 B = 0 生成偏移，在结果出队后叠加输出基址。

### 3. 预取和特征分发

1. 地址 FIFO 达到几乎满阈值且当拍不出队时，暂停推进地址生成。`stall_cnt` 达到 9 且没有消费时也暂停发出新项。两处限制分别保护地址队列和在途数据容量。
2. 补边标记延迟 8 拍后与 `tile_sm_rvalid` 取或作为数据写使能。两者同拍时选补边值，队列只写一项。正常用例应核对二者是否冲突。元数据由 `val_out_case1` 独立写入。
3. 单 Lane 使用 Lane 2。双 Lane 按 `read_sm_cnt` 奇偶选路，偶数用 Lane 1，奇数用 Lane 2。分发掩码为零时不发远端包，仍可本地消费。掩码非零时，所选发送通路可用才允许同时弹出数据和元数据。
4. 接收特征要求 Lane 1 或 2 上的类型为 4 且 `tpacket=0`。特征接收逻辑中 Lane 2 受 `overflow_full` 限制，Lane 1 的特征 ready 固定为高。顶层还要合并权重接收器的 ready。

单双 Lane 由 `te_conv_cmd.v` 第 139～154 行的条件决定。下表的二元组为输入、输出通道组数的**减一编码**，只描述选择双 Lane 的条件。核宽 1 的条件没有额外检查步幅位。

| 核宽 | 步幅 | 触发双 Lane 的通道组编码 |
| --- | --- | --- |
| 1 | 不限 | (1,1)、(3,0)、(3,1)、(7,1)、(7,3)、(15,3)、(31,3)、(3,3)、(15,7)、(7,7) |
| 3 | 1 | (15,0)、(7,1)、(7,0)、(1,1)、(3,1)、(1,0) |
| 5 | 1 | (1,0)、(1,1) |
| 7 | 1 | (1,0) |
| 3 或 5 | 2 | 此判定不再限制通道组编码 |

### 4. 窗口计算与部分和归并

**窗口推进。** 本地读出与对端特征按行选择和 pattern 写入行缓冲。四方行同步或步幅专用条件使 `line_shift_all` 生效，窗口达到配置深度并排除上方虚拟行后产生 `cim_fill_full_pls`。宏组掩码进一步限定实际计算。7×7、步幅 2 时还要检查 `tile_cross_sync_t0213`。在 `line_shift_all` 有效时，偶数 Tile 的专用高度计数上限须大于 6 且 `line_shift_cnt=5`，奇数 Tile 则须大于 7 且计数为 6。

**两级部分和。** 每个宏组每拍给出四个有符号 16 位值。`te_psum` 沿有效拍按通道累加，模式 `00` 每拍输出，`01/10` 两拍一组，`11` 四拍一组。有效流中断会复位分组计数。发送结果由四个 18 位值组成，目标 Tile 由发送端 `tid` 指定。Core 互连按 Tile 加法模式进一步归并，接收侧每路得到四个有符号 20 位值。

### 5. 量化与激活

每路 `te_quantilization` 一次处理四个通道。对通道 i（0～3），将 `psbus_rx_data[i*20 +: 20]` 和 `fm_out_bias[i*16 +: 16]` 按有符号数相加，得到 21 位 x。右移量 s 取 `fm_out_shift[i*4 +: 4]`。在 `psbus_rx_valid` 有效的上升沿登记量化结果，随后 `te_psbus_rx` 按精度判断符号，开启 ReLU 时将负值置零。

| 输出 | 常规移位编码 s | 饱和范围 | 四个通道的有效位 |
| --- | --- | --- | --- |
| INT8 | 0～13 | −128～127 | 低 32 位，每通道 8 位 |
| INT16 | 0～5 | −32768～32767 | 全部 64 位，每通道 16 位 |

在表内范围，s 大于 0 时先算术右移，再加原数的位 `x[s-1]`，最后饱和。恰好半个单位向正方向取整，例如 s = 1 时，3 得 2，−3 得 −1，−1 得 0。s = 0 不加舍入位。INT8 的零移位有例外，见下文。

**位切片边界。** 下列结果由 `te_quantilization.v` 静态推导，按 ReLU 关闭描述。它们可用于复现实现行为，不能据此认定所有编码均为有效业务配置。

- INT8、s = 0 时，`macro_out_sum_remain` 取 `x[19:7]`，判饱和时按位 19 判断正负。若加偏置使位 20 和位 19 不同，结果相当于先把 x 截为有符号 20 位再饱和。例如 `524287 + 1` 得 −128，`−524288 − 1` 得 127。实际任务能否到达这两个输入边界须结合上游累加范围检查。
- INT8 的 s = 14～15 和 INT16 的 s = 6～15 都进入溢出判定的默认分支，13 位余段为 `{1'b0, x[19:8]}`。只要 `x[19:8]` 非零，即按正溢出处理。例如 x = −1 时分别得到 127、32767。
- 当上述默认分支的余段为零时，INT8 取 `x[6:0]`。INT16 的高段取 `x[14:7]`；s = 6～13 时低段仍取 `x[s +: 7]` 并加 `x[s-1]`，进位加到高段；s = 14～15 时低段取 `x[6:0]`，舍入位为 0。高段进位溢出时仍钳位到 32767。例如 x = 128、INT16、s = 6 得 130。

### 6. 写口仲裁与地址重排

结果队列 0～3 共用写口 0，4～7 共用写口 1。每组优先选择编号最小的非空队列。`we[1:0]` 为 `01` 时把低 128 位放在下半并清零上半，为 `10` 时把低 128 位移到上半并清零下半，其余情况传出完整 256 位。以 a 表示输出基址与偏移相加后的 17 位地址，INT8 直接使用 a，INT16 经 `sm_addr_convert` 重排为 `{a[16:13], a[0], a[12:1]}`。比较写回时需同时记录端口、写使能、转换后地址和有效数据。

## 5.2.5 关键状态机

下图归纳一条正常命令的控制阶段。RTL 用多组寄存器和计数器实现这些阶段。开始计算后仍可预取后续数据，部分和接收及结果写回也能独立推进。

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Capture : 采到命令
    Capture --> Prefetch : 卷积配置生效
    Prefetch --> Start : 已发出未消费项达到 9
    Prefetch --> ShortWait : 末轮末项满足短任务条件
    ShortWait --> Start : 短任务启动脉冲
    Start --> Sync : start_calc 发出本地通知
    Sync --> Compute : 四方就绪后产生 cmd_go_good
    Compute --> Compute : 继续填行或切换到下一轮
    Compute --> Count : 末轮填充结束
    Count --> Done : 计数到 63
    Done --> Idle : 计数到 64
```

**图 5.2-2　预取、同步计算和命令完成。** 返回 Idle 表示本次命令已发出完成通知。写回不受图中阶段划分限制。

**常规和短任务启动。** `fin_addr_gen` 在新命令时清除 `calced`。当 `calced=0` 且 `stall_cnt==9` 时走常规路径。若已是末轮（`brush_all_cnt==brush_all_cnt_max_m1`）、`brush_last=1` 且 `calced=0`，则按下表判断是否提前触发 `too_small_go`，避免短任务一直等待凑够 9 项。

| `brush_bypass` | 触发短任务的边沿前条件 |
| --- | --- |
| 0 | `stall_cnt < 8` |
| 1 | `stall_cnt < 9` |

短任务触发时置 `calced` 和 `too_small_go_flag`。随后 `too_small_go_cnt` 递增，边沿前为 10 时置 `too_small_go_pipe`，为 11 时清除。常规条件或该脉冲使 `start_calc_pre` 置位，下一拍 `start_calc` 有效。

**四方同步。** 本地通知 `cmd_go_pulse_long` 持续两拍。每个对端输入须连续两拍为高才登记就绪，四方可以先后到达。就绪位齐全后，`cmd_go_synced` 经寄存得到 `cmd_go_good`，再下一拍置 `tensor_doing`。`tile_cross_sync_to_otx` 是启动通知与数据同步信号的或，计算中由后者通知行推进。核对对端来源时按 [Core 的同步连线](core_top.md) 映射，不能假定 `from_ot0` 总是 Tile 0。

**行推进和结束。** `h_brush_fill_finish` 要求以下三项同时成立：

- `line_shift_all=1`，允许行推进。
- `lines_no_rolling=0`，或 `fbuf_line_ptr==line_buf_depth0123`。
- `fm_line_fill_cnt==feat_in_h_real_m1`，已到含补边的末行。

若此时 `h_brush_cnt==brush_all_cnt_max_m1`，则登记 `conv_done_status=1`。设此前状态和计数均为 0，F0 为首次采到末轮填充结束的上升沿。下表取各计算时钟上升沿之后的值，期间时钟连续、没有复位或新启动。

| 边沿 | `conv_done_status` | `conv_done_status_cnt` | `cmd_done_pulse` |
| --- | --- | --- | --- |
| F0 | 1 | 0，计数逻辑仍看到旧状态 0 | 0 |
| F1～F62 | 1 | 1～62 | 0 |
| F63 | 1 | 63 | 1 |
| F64 及以后 | 1 | 64，保持 | 0 |

`te_top` 将 `conv_done_pulse` 直连 `cmd_done_pulse`。完成状态由复位或 `conv_start_pulse_dly` 清除，读状态不会清除它。计数逻辑不检查结果 FIFO 或 SM 写响应，因此 F63 只能用来检查命令时序，末笔结果需在存储通路独立核对。

## 5.2.6 IP 调用与实例分工

编译入口为 `../filelist/aicore_design.f` 和 `tensor/te_top.f`，宽度与构建条件见 `common/common.vh`、`tensor/tensor_define.vh`。下表按一个 `tile_top.u_te_sys` 的数据流列出主要实例，包含下级模块内的子实例。

| 环节 | 模块与规模 | 分工 |
| --- | --- | --- |
| 发令 | `te_conv_cmd`、`go_sampler` | 采样命令、译码、查表、选择 Lane，生成调试字段与错误状态 |
| 预取 | `fin_addr_gen`、`addr_translator`、`sync_fifo_afe`、`prefetch_python_fifo` | 生成读索引，转换 SM 地址，缓存地址、数据和分发信息，控制计算启动 |
| 装载 | `te_pt_rcv`、`te_wt_rcv` | 分别接收 pattern 和权重类包，按来源报告装载完成 |
| 特征窗口 | `te_fm_conv`、`te_idx2fpat`、行缓冲 | 还原 pattern，分发本地及远端特征，控制填行、滚动和计算 |
| 存内计算 | 4 个 `macro_group` | 每组接收各自的权重、输入窗口和计算使能，输出四个部分和，参见 [CIM 阵列](cim_array.md) |
| 部分和发送 | `tcross`、`te_psbus_tx`、4 路 `te_psum` | 组织宏组输出，按模式累加并发送至 Core 的 `te_ps_interconnect` |
| 部分和接收 | `te_psbus_rx`、8 路 `te_quantilization` | 加偏置、量化、ReLU，按输出位置组包，送入八路结果 FIFO |
| 写回 | `addr_translator`、双口仲裁逻辑、`sm_addr_convert` | 计算偏移，选择待写数据，叠加基址并按精度重排地址 |
| 调试 | `te_regfile`、`com_intr`、组 0 的 `tsensor_wrapper` | [APB](apb_debug.md) 状态回读、错误上报和[温度传感器](tv_sensor.md)访问 |

行缓冲包括 `fbuf_roll5`、`fbuf_roll5_2w`、`fbuf_roll4_2w`、`fbuf_roll4`、`fbuf_roll4_3w`、`fbuf_roll3` 等变体。定位填行问题时要跟踪当前配置实际选通的写口和行指针。

普通 RTL 分支的每个宏组包含一个 512×512 和一个 64×512 的 CIMD 包装实例，故每 Tile 是四个宏组、八个包装实例。`MACRO_GROUP_NETLIST` 选择替代实现，不应把网表和普通分支重复统计。包装实例数也不能直接当作版图宏数。

## 5.2.7 其他设计信息与验证

### APB 调试与命令回读

在 Core 的 16 位地址空间内，TE 地址为 `{Tile 编号[3:0], 4'h0, offset[7:0]}`。例如 Tile 2 的首个命令字在 `0x2044`。本页内 `0x00～0xA0` 选 `te_regfile`，`0xA1～0xAF` 读零，`0xB0～0xFF` 选宏组 0 的温度传感器。

以下时序相对 TE 的 `pclk`。读操作在 `psel && !pen && !pwr` 的上升沿登记，读数据由延迟一拍的片选选出。写操作在 `psel && pen && pwr` 时提交。若从 Core 外侧发起访问，还要计入 [Core APB 桥](core_top.md) 的等待时间。

| 页内偏移（十六进制） | 读回内容或写入作用 |
| --- | --- |
| `00、04、08` | 拆分、加法与分块配置，pattern 和 SM 计数 |
| `10、14、18` | 步长、输出点基值和输出通道基值 |
| `1C、20` | 输入、输出 SM 基址 |
| `24、28` | 输入、输出宽高 |
| `2C、30` | 通道组、核尺寸、步幅及补边、布局、ReLU、精度 |
| `34、38、3C、40` | 依次为读行、读通道、写行、写通道地址步长 |
| `44～5C、60～78` | `db_cmd` 和 `db_scmd`，各七个 32 位字 |
| `7C` | 位 16 为保持的 `conv_done_status`，`[10:0]` 为末轮编号 |
| `84` | `[10:0]` 为当前轮号，`[20:16]` 为读计数 |
| `88、8C` | `88[11:0]` 为 Lane pattern，`88[27:16]` 为本地 pattern；`8C` 为行 0 状态 |
| `0C、80、90、94` | 无有效读分支，默认读零。`94` 虽有地址定义，未接入读选择 |
| `98、9C、A0` | 错误状态、错误屏蔽、写 1 清除请求，均使用低四位 |

两组命令快照都接 `cmd_reg`。按地址递增，每隔 4 字节取一字，前六字从低到高拼成 `cmd[191:0]`，末字的 `[16:0]` 补上 `cmd[208:192]`。读取期间应保持命令不变。`0x64` 是第二组的第 2 个字，不能用两组读数重建前后两条命令。

### 错误与中断

在 `te_conv_cmd` 的 `conv_start_pulse` 有效时检查下表条件。宽、高错误检测比计算字段各多检查一位。核尺寸通过这里只代表编码未触发错误，仍要核对配置查表是否命中。

| `98/9C/A0` 位号 | 状态 | 置位条件 |
| --- | --- | --- |
| 0 | `error_size_w` | `cmd_reg[63:52] > 2047` |
| 1 | `error_size_h` | `cmd_reg[75:64] > 2047` |
| 2 | `error_kernel_w` | `kernel_w_m1` 不在 0、1、2、3、4、6 中 |
| 3 | `error_kernel_h` | `kernel_h_m1` 不在同一集合中 |

复位清零全部错误。其余情况下，四个清除条件先于四个置位条件，每组都按位 0 到位 3 的顺序检查，同拍只执行第一个命中分支。例如原状态为 0，输入宽、高同时越界，只置位 0。若清除位 0 与新的核高错误同拍到达，只处理清除。建议先保存命令快照，逐位写 `0xA0`，每次回读 `0x98`。

`0x9C` 复位为 0，写 1 屏蔽相应来源，写入受跨时钟握手控制。`com_intr` 将未屏蔽的错误取或，在 `clk_aon` 域检测上升沿并产生 `intr` 脉冲。若已有未屏蔽错误保持有效，新增错误未必形成新的上升沿，排查时应一并读取状态和屏蔽值。

### 联调顺序与验证场景

先从命令快照还原减一编码、步幅、补边和地址，并检查装载去向。随后在每次行推进时记录 SM 读请求和返回、Lane 的 `tvalid/tready/tpacket`、pattern 及行指针。比较结果时，从宏组部分和按目标 Tile 追到归并输入，再逐通道核对偏置、移位、激活和写地址。统计吞吐时应计入 SM 返回等待、Lane 停顿和对端同步时间。

下表为静态分析给出的验证方案，未执行 RTL 仿真。“复现”用于检查现有分支行为，“待确认”需要结合系统激励或存储回读判断。

| 编号与章节 | 初态与激励 | 观察点和预期 | 依据 |
| --- | --- | --- | --- |
| TE01 · 5.2.1、7 | 两域复位后，Tile 2 在 E0 发单拍命令，保持该任务 | E1 预启动，E2 启动预取。读 `0x2044`、`0x2060` 均得命令低字，`0x205C`、`0x2078` 的低 17 位相同 | 静态推导 |
| TE02 · 5.2.1 | 空闲后连续两拍拉高 go，命令由 A 改为 B | `cmd_reg` 第二拍改为 B，延迟上升沿只产生一次启动 | 复现 |
| TE03 · 5.2.2 | Lane 0、1、3 同拍向组 1 写不同权重，随后去掉 Lane 3 | 首拍选择 3，次拍选择 1。分别比对组写数据和各源末拍 done | 复现 |
| TE04 · 5.2.5 | `calced=0`，末轮末项。非旁路试计数 7、8；旁路试 8、9 | 两组各只有前者触发 `too_small_go`。旁路计数 9 命中常规路径。跟踪短任务计数 10、11 和两级启动信号 | 静态推导 |
| TE05 · 5.2.3、5 | 本地和两个对端就绪，第三个对端先高一拍，隔一拍再连续高两拍 | 单拍不补齐就绪位；连续两拍后才允许 `cmd_go_good`，下一拍置 `tensor_doing` | 静态推导 |
| TE06 · 5.2.4 | 单 Lane、双 Lane 分别设置远端目的，阻塞选中的发送路径，再解除 | 单路查 Lane 2，双路偶数查 1、奇数查 2。发送路径不可用时不弹出，恢复且有读请求时数据和元数据一起弹出 | 静态推导 |
| TE07 · 5.2.4 | 3×3、5×5，步幅 1，上左补边，输入和补边字节不同 | 上方分别补 1、2 行。核对首末行列的读地址、补值与 12 位 pattern，真实数据按 `tile_sm_rvalid` 计入 | 静态推导 |
| TE08 · 5.2.4 | 使补边标记延迟 8 拍后与真实读返回同拍有效 | 数据 FIFO 只写一项，取补边值。检查正常 SM 时序能否出现碰撞及后续元数据对齐 | 复现，待确认 |
| TE09 · 5.2.4 | 7×7、步幅 2，专用高度上限大于 7，观察连续行推进 | `line_shift_all` 有效时，在计数 5、6 分别核对偶数、奇数 Tile 的 `tile_cross_sync_t0213` 和 0/2、1/3 配对 | 静态推导 |
| TE10 · 5.2.4 | `te_psum` 同一通道连续送 1、2、3、4，再在第二项后插入空拍重试 | 连续时模式 `00` 逐项输出，`01/10` 得 3、7，`11` 得 10。空拍复位分组计数，检查不跨空拍拼组 | 静态推导 |
| TE11 · 5.2.4 | s = 1，关闭 ReLU。INT8 送 x = 255、−259、3、−3；INT16 送 65535、−65539 | INT8 得 127、−128、2、−1；INT16 得 32767、−32768。打开 ReLU 后所有负值归零 | 数值推导 |
| TE12 · 5.2.4 | 关闭 ReLU，INT8 零移位令加偏置后的结果越过 20 位范围；另以 x = −1 测 INT8 的 s = 14 和 INT16 的 s = 6 | `524287 + 1` 和 `−524288 − 1` 分别得 −128、127；后两项分别得 127、32767 | 复现，待确认 |
| TE13 · 5.2.4 | 队列 0、2、4、7 各有一项，其余空，不再写入 | 两口先选 0、4，下一次选 2、7。核对半字使能和数据。地址和为 `0x0003` 时 INT8 写 `0x0003`，INT16 写 `0x1001` | 静态推导 |
| TE14 · 5.2.5、7 | 末轮填充结束后继续采样至写回和回读完成 | 分别记录 F0、`0x7C` 位 16、F63 单拍 done、两口最后非零 `tile_sm_we0/1`、地址及 SM 回读。逐有效段比对，实测各事件先后 | 存储时序待确认 |
| TE15 · 5.2.7 | 状态清零，先同时置命令位 63、75，再让清位 0 与核高错误同拍 | 第一次只置位 0，第二次只清位 0。单独屏蔽位 0 后再触发输入宽错误，检查状态记录且无该来源的中断 | 优先级复现 |

### 定位依据

路径相对远端 `Dubhe/design/rtl/`。未标目录的 RTL 文件在 `tensor/` 下。行号用于定位，复核时以模块和信号名为准。

| 文件与行号 | 核对内容 |
| --- | --- |
| `../filelist/aicore_design.f:7`、`te_top.f`、`tile_top/tile_top.v:277、772～785、880～1120、1620～1641、2109～2112、2407` | 编译入口、门控、TE 例化、存储通路、装载完成与页选 |
| `common/go_sampler.v:27～58`、`te_conv_cmd.v:101～183、4078～4079、4110～4133` | 命令采样、Lane 选择、位段、快照及错误优先级 |
| `fin_addr_gen.v:640～740、810～895`、`te_top.v:444～529、751～818` | 预取、短任务、启动同步与队列 |
| `te_pt_rcv.v:48～96`、`te_wt_rcv.v:230～714、1552 起` | 包过滤、组选择、配置装载和完成返回 |
| `te_fm_conv.v:1402～1437、1493～1569、2203～2212、2758`、`te_top.v:1164` | 行同步、末轮填充和完成计数 |
| `te_fm_conv.v:1845～1892、2320～2617、4227、4268、4317～4416`、`te_psbus_tx.v`、`te_psum.v` | 行缓冲、宏组、部分和发送和累加 |
| `te_psbus_rx.v:1220、1403、1818 起及 2567～2844`、`te_quantilization.v:41～174`、`common/sm_addr_convert.v` | 量化、ReLU、结果缓存、仲裁与地址转换 |
| `te_top.v:401～417`、`te_regfile.v:94～132、238～318、350～456`、`common/com_intr.v:96～132` | 片选、寄存器读写和错误脉冲 |

`Dubhe/verification/core_top/test/te_plant/` 下可见 `cmd_switch`、`cross`、`ctest`、`power` 等目录，尚未确认其中的用例覆盖范围和回归结果。

### 原文图解

以下图片和图注来自 `Dubhe/doc/spec/tensor_engine/` 相关资料，便于对照布局和字段。读图时以当前 RTL 为准：每通道输出移位占 **4 位**，第二组命令快照从 **0x60** 开始且与第一组同源，TE 的 SM 写口没有 ready。

![宏单元和Tile的计算组织。配合上方说明检查每个Tile四个MACRO的部分和流向。](assets/tensor_engine/fig-01.png)

**图组 1**　宏单元与Tile组织。

![不同kernel尺寸的输入Pattern布局。不同颜色表示行移位后送入CIM的feature次序。](assets/tensor_engine/fig-02.png)

**图组 2**　kernel与Feature Pattern的布局示例。

![3×3卷积Pattern行列映射，适用于检查feature buffer填充及输入通道布局。](assets/tensor_engine/fig-03.png)

**图组 3**　3×3卷积的feature pattern。

![寄存器命令字段快照。核对尺寸、地址、stride及padding配置。](assets/tensor_engine/reg-01.png)

**寄存器表 1**　TE卷积命令和配置快照。

![输出移位和bias寄存器字段。输出通道字段跨越多个寄存器。](assets/tensor_engine/reg-02.png)

**寄存器表 2**　输出通道移位与bias字段。

## 5.2.8 小结

每个 Tile 的 TE 从本地 SM 预取特征，驱动四个宏组。四个 Tile 先交换启动通知，再按行同步推进窗口。排查停顿时，先看预取是否触发 `start_calc`，再看四方就绪和 `line_shift_all`。排查结果时，沿部分和的目标 Tile 跟踪量化、写口和 SM 回读。末轮填充决定完成计数的起点，`cmd_done_pulse` 标记命令完成，末笔数据是否落存由存储侧核实。
