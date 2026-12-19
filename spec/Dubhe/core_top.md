# 5.1 Core 顶层模块（core_top）

一个 `core_top` 把四个 Tile 接到两组对外 AXI 主接口、一条跨 Core 环路和一个 APB 调试入口。四个 Tile 各有一条 RVS 访存通路，共享 Load、Store、Resizer、锁和屏障。**只有 Tile 0 的 Load 和 Resizer 命令接到共享引擎**。Store 则按 Tile 分别返回完成信号。排查任务挂起时，先看由哪个 Tile 发命令，再看对应的完成通路。

对应 [NPU 子系统详细设计方案第五章](../NPU子系统详细设计方案.md#sec-5)。以下以 `Dubhe/design/rtl/core_top/core_top.v` 为准，端口方向均相对单个 Core。`core_4_top.v` 中的 `u_core_top0` 至 `u_core_top3` 展示了四核接法，`core_id` 依次为 0、1、2、3。该封装共含 16 个 Tile，具体 SoC 是否采用此封装需看集成清单。

```mermaid
flowchart LR
    host["主机 APB"] --> bridge["apb3_to_apb2"] --> decode["apb_1m13s"]
    decode --> tiles["Tile 0 ～ 3"]
    decode --> cfg["QoS 寄存器"]
    decode --> dev["共享外设及中断控制"]
    tiles <-->|"四路 RVS AXI"| rv["rv_axi_4m3s"]
    rv <--> dbg["PLIC / Debug"]
    rv <-->|"S1"| rp["RVS 缓冲与流水"] <--> sys["系统互连"]
    tiles <-->|"部分和"| ps["te_ps_interconnect"]
    tiles <-->|"其余 Lane"| ib["InnerBus"]
    ib <-->|"Tile 0 Lane 3"| br["Barrier"]
    br <--> tiles
    prev["上一 Core"] -->|"565 位"| ib -->|"565 位"| next["下一 Core"]
    tiles -->|"Tile 0 启动 Load、Resizer"| eng["Load / Store / Resizer"]
    eng <-->|"搬运数据"| ib
    eng <--> arb["engine_3m1s_DW_axi"] <--> ep["Engine 缓冲与流水"] <--> sys
    cfg -.->|"ARQOS / AWQOS 直连"| sys
    cfg -.->|"rvs_arqos 位 0"| pvt["PVT 选择"]
```

**图 5.1-1　单 Core 的主要连接。** 双向箭头表示请求与返回或双向数据。图中 Tile 0 发出的命令仅指 Load 和 Resizer。Tile 0 的 Lane 3 经 Barrier 连接 InnerBus，其他直连路径未逐根画出。

## 5.1.1 接口与时序

### 启动与使用顺序

1. 先提供 `clk` 和 `apb_pclk`，按系统复位流程拉低 `resetn`、`apb_prstn` 和调试模块的 `por_rstn`。正常功能模式下 `scan_mode=bist_mode=0`，保持 `core_id` 固定。三个复位入口的作用范围见下表。
2. 等待相应的内部复位释放且门控时钟开始运行。`apb_pready` 复位值为 1，单独观察它无法判断 APB 域是否已开始采样。
3. 在地址通道空闲时配置 QoS，按需要设置中断屏蔽。要验证写入，可紧接着发读事务。主机在 `apb_psel && apb_pen && apb_pready` 的上升沿采样读数据。
4. 由 Tile 发起计算或搬运。按任务检查 `rvs_load_done`、`rvs_resizer_done`、`store_done[i]` 或 `barrier_done`。`err_intr` 是错误事件指示，不能用来判定任务完成。

### 时钟、复位、控制与测试

下表及后续各表中，未标位宽的端口均为 1 位，端口均未声明 `signed`。`core_top.v` 共 124 个端口声明，其中 `clk_aon_8x` 仅在定义 `FPGA` 时存在。

| 输入 | 输出 | 连接与用途 |
| --- | --- | --- |
| `clk`、`resetn` | `axi_sclk` | 主时钟及低有效复位。`u_axi_pipe_rvs` 将其输入 `core_clk_gated` 直接送出为 `axi_sclk` |
| `por_rstn` | `ndmreset` | 调试模块的上电复位与非调试复位请求。`u_core_rst_gen.ndmreset` 在本层接 0，复位请求由外部系统处理 |
| `apb_pclk`、`apb_prstn` | `o_apb_clk` | APB 时钟和低有效复位。`o_apb_clk` 直通 `apb_pclk`，内部访问使用 `pclk_gated` |
| `s_clk`、`s_rstn` | `o_s_clk`、`o_s_rstn` | 跟随跨 Core 接收、发送数据的时钟及低有效复位，见下文环路说明 |
| `core_id[1:0]`、`int_src[3:0]` | `err_intr` | Core 编号与送入 PLIC 的外部中断源。`err_intr` 另由 Core 级 `int_ctrl` 产生 |
| `iso_en` | — | 顶层声明为隔离使能，本文件未见消费者，不能据此推断端口会被钳位 |
| `tck`、`tms`、`tdi` | `tdo`、`tdo_out_en` | `u_rv_debug` 的 JTAG 时钟、模式、输入、输出及输出使能 |
| `scan_mode`、`bist_mode`、`clk_aon_8x`（FPGA） | — | 扫描、自检模式和 FPGA 附加时钟 |
| `WME6`、`WM6[1:0]`、`WME5`、`WM5[1:0]` | — | 传给各 Tile 的存储器控制端口，具体编码由下层存储器定义 |
| `TEST__RESET_N_CBIST`、`TEST__DFT_CLK`、`TEST__TDR_RESET_N_CBIST`、`TEST__TDR_SEL_CBIST` | — | CBIST 复位、测试时钟、TDR 复位与选择 |
| `TEST__TDR_SHIFT_CBIST`、`TEST__TDR_CAPTURE_CBIST`、`TEST__TDR_UPDATE_CBIST`、`TEST__TDR_SIN_CBIST` | `TEST__TDR_SOUT_CBIST` | TDR 移位、捕获、更新及串行数据。串行链经过 Tile 0 → 1 → 2 → 3 |

**复位释放。** 以下以正常模式、初始复位充分拉低、时钟连续为前提。以 `resetn` 拉高后第一个 `clk` 上升沿为 C1。C2 后 `bus_rstn` 和 `per_rstn` 释放，C4 后 `core_rstn` 释放。C5 开始计数，C19 后计数到 15，C20 才按旧值 15 拉高 `core_clk_en`。APB 域另行计时，从 `apb_prstn` 释放后第一个 `apb_pclk` 上升沿 P1 起，P2 后 `preset_n_sync` 释放，P3 至 P9 计至 7，P10 后 `pclk_en` 拉高。这里给出的是使能寄存器更新时间，首个门控时钟沿还取决于门控单元。测试模式下复位同步有旁路，不套用这些周期数。

### AXI 主接口

两组端口的名称由前缀 `rvs_` 或 `engine_` 与下表后缀直接拼接。例如 `araddr` 对应 `rvs_araddr[39:0]` 和 `engine_araddr[39:0]`。`ID` 表示各通道标识符宽度，RVS 为 8 位，Engine 为 7 位。每组 37 个端口。

| 通道 | Core 输出后缀 | Core 输入后缀 |
| --- | --- | --- |
| AR 读地址 | `araddr[39:0]`、`arburst[1:0]`、`arcache[3:0]`、`arid[ID-1:0]`、`arlen[7:0]`、`arlock`、`arprot[2:0]`、`arsize[2:0]`、`arvalid`、`arqos[3:0]` | `arready` |
| AW 写地址 | `awaddr[39:0]`、`awburst[1:0]`、`awcache[3:0]`、`awid[ID-1:0]`、`awlen[7:0]`、`awlock`、`awprot[2:0]`、`awsize[2:0]`、`awvalid`、`awqos[3:0]` | `awready` |
| W 写数据 | `wdata[511:0]`、`wstrb[63:0]`、`wlast`、`wvalid` | `wready` |
| R 读返回 | `rready` | `rdata[511:0]`、`rid[ID-1:0]`、`rlast`、`rresp[1:0]`、`rvalid` |
| B 写响应 | `bready` | `bid[ID-1:0]`、`bresp[1:0]`、`bvalid` |

每个通道在自身 `valid && ready` 的上升沿传输一拍。512 位数据占 64 字节，`wstrb[j]` 对应 `wdata[8*j +: 8]`。读突发收尾还需 `rlast`，写数据的 `wlast` 握手与 B 响应是两个事件。通道停顿时应保持当前有效载荷稳定。QoS 由 APB 寄存器直出，运行中改写的约束见 5.1.7。

**流水示例。** 假设对应通路初始为空、两级转发均可推进、接收方一直就绪。以内部 AR 在深度 1 缓冲入口握手的时钟沿为 E0。空缓冲可直通，E0 后第一级持有请求，E1 后第二级持有请求，E2 后深度 2 FIFO 非空、对外 `arvalid` 有效，最早 E3 对外握手。R/B 方向先写 FIFO，再经过两级转发。仲裁等待、已有积压及下游停顿均会增加延迟。

### Core 间环路与调试总线

| 接口 | 输入 | 输出 |
| --- | --- | --- |
| Lane 3 接收 | `core_lane3_rx_tdata[564:0]`、`core_lane3_rx_tvalid` | `core_lane3_rx_tready` |
| Lane 3 发送 | `core_lane3_tx_tready` | `core_lane3_tx_tdata[564:0]`、`core_lane3_tx_tvalid` |
| APB | `apb_psel`、`apb_pen`、`apb_pwr`、`apb_paddr[15:0]`、`apb_pwdata[31:0]` | `apb_prdata[31:0]`、`apb_pready` |

环路按 0 → 1 → 2 → 3 → 0 单向连接，`tready` 反向返回。每个方向在相应随路时钟沿同时满足 `tvalid && tready` 时传输一个 565 位包。接收端先经 `u_in_pipe0_reg_handshake`，再经 `u_ibus_asyncut` 跨入本 Core。非 FPGA 分支的 `u_dft_sclk_ckmux` 把选择端接 0，I0 接 `s_clk`。FPGA 分支把 `s_clk_dft` 固定为 0，该分支的跨 Core 使用方式待确认。

### APB 读写时序

`apb_pwr=1` 为写，0 为读。外部建立阶段 `apb_psel=1、apb_pen=0`，访问阶段 `apb_pen=1`。等待期间主机保持片选、方向、地址和写数据。桥内 `m_psel/m_pen` 分别表示内部片选和访问使能。下表以独立事务的建立阶段采样沿为 E0，时钟为 `pclk_gated`，各行先看沿前握手，再看沿后结果。

| 边沿 | 写 `0xA000` | 读 `0xA000` |
| --- | --- | --- |
| E0 | 桥锁存请求，内部进入建立阶段，`apb_pready` 保持 1 | 桥锁存请求，内部进入建立阶段，`apb_pready` 降为 0 |
| E1 | 外部写握手完成，沿后 `m_pen=1`，QoS 仍是旧值 | 外部等待，寄存器块采样读值至 `apb_prdata_ct`，沿后 `m_pen=1` |
| E2 | 内部写命中，四个 QoS 字段同时更新，外部可已进入下一笔建立阶段 | 桥采样 `m_prdata` 至 `apb_prdata`，沿后 `apb_pready=1` |
| E3 | 前一笔写无需再等待 | 主机握手并取得读数据 |

例如写后紧接读，写的 E2 同时是读的 E0。寄存器在该沿用旧的内部地址和数据提交写入，下一沿才采样新读值。若写握手后立即停钟或复位，内部提交可能尚未发生。桥的 `apb_prdata` 没有复位赋值，首次有效读之前不能假设为零。

## 5.1.2 关键数据结构

### AXI 通道载荷

顶层用 `RVS_*_W` 和 `ENGINE_*_W` 定义内部字段位数。下表的字段从高位排到低位，大小写对应参数名中的字段，如 `RVS_ARADDR_W=40`、`ENGINE_ARID_W=7`。`VALID` 和 `READY` 单独传递。两组外部端口的位宽直接写在声明中，单改内部参数不会同步修改端口。

| 内部宽度参数后缀 | 字段和位数 | RVS / Engine 总位数 |
| --- | --- | --- |
| `ARFIFO_W`、`AWFIFO_W` | ADDR 40、BURST 2、CACHE 4、ID 8 或 7、LEN 8、LOCK 1、PROT 3、SIZE 3 | 69 / 68 |
| `WFIFO_W` | WDATA 512、WLAST 1、WSTRB 64 | 577 / 577 |
| `RFIFO_W` | RDATA 512、RID 8 或 7、RLAST 1、RRESP 2 | 523 / 522 |
| `BFIFO_W` | BID 8 或 7、BRESP 2 | 10 / 9 |

### InnerBus 包和专用命令

在 `u_rs2ibus_pipe_ready` 的输入拼接处，Resizer 的一个传输拍按下表打包。`CORE_LANE_DATA_WIDTH=565`，其中有效数据为 512 位，其余 53 位为随包信息。此处位段用于检查 **Resizer 到 InnerBus 的缓冲**，跨 Core 节点内部的路由处理另见 [InnerBus](innerbus.md)。

| 位段 | 输入字段 | 含义 |
| --- | --- | --- |
| `[564]` | `rsz_tx_tpacket` | 顶层固定 1，Load 的 `lds_tx_tpacket` 固定 0 |
| `[563]` | `rsz_tx_tlast` | 末拍标记 |
| `[562:559]` | `rsz_tx_ttype` | 类型，`LANE_TYPE_WIDTH=4` |
| `[558:542]` | `rsz_tx_tid` | 17 位标识 |
| `[541:512]` | `rsz_tx_tuser` | 30 位用户侧带 |
| `[511:0]` | `rsz_tx_tdata` | 512 位数据 |

`common/common.vh` 定义 `LOAD_CMD_WIDTH=217`、`RESIZER_CMD_WIDTH=277`，分别用于 `rvs_load_cmd` 和 `rvs_resizer_cmd`。锁申请 `tN_lock_cmd` 为 36 位，释放 `tN_release_cmd` 为 3 位，N 为 Tile 编号 0～3。TE 部分和通路独立于上述 565 位包，`tensor_define.vh` 给出的发送、接收数据宽度分别为 72 和 80 位，`PSID_WIDTH=2`，`PSUSER_WIDTH=26`。

### Core 级 APB 地址与 QoS

`u_apb_1m13s` 在 `m_psel` 有效时用 `m_paddr[15:12]` 选择 13 路中的一路。以下是单个 Core 的 16 位局部地址。每页 4 KiB，页内有效偏移取决于接收模块。

| 高四位 | 片选 | 目标 |
| --- | --- | --- |
| `0～3` | `apb_psel_t0` 至 `apb_psel_t3` | 对应 Tile 的二级译码 |
| `4、5、6` | `apb_psel_ld`、`apb_psel_st`、`apb_psel_rz` | Load、Store、Resizer |
| `7、8、9` | `apb_psel_lk`、`apb_psel_br`、`apb_psel_ib` | Lock、Barrier、InnerBus |
| `A、B、C` | `apb_psel_ct`、`apb_psel_tv`、`apb_psel_int_ctrl` | Core QoS、PVT、Core 中断 |
| `D～F` | 无片选 | 读多路器默认选 `i_apb_s0_prdata`，可能返回 Tile 0 保留的旧值。顶层无 `PSLVERR` |

`core_top_regfile.xlsx` 的 `Sheet1!A1:H11` 将 `0xA000～0xA0FF` 列为 256 字节窗口，唯一寄存器 `axi_qos` 偏移为 0。建议软件只使用 **`0xA000`**。RTL 将 `m_paddr` 零扩展至 32 位，`u_core_top_reg` 使用默认参数 `p_addr_mask=32'h000000FF`、`p_axi_qos_addr=0`。结合页选后，所有 `0xAx00`（x 为任意十六进制数）都命中同一寄存器。A 页内低 8 位非零的地址写入无效，读返回零。

| 位段 | 属性与复位值 | `u_core_top_reg` 输出 | 顶层连接 |
| --- | --- | --- | --- |
| `[3:0]` | RW，0 | `o_axi_qos_rvs_arqos` | `rvs_arqos`，位 0 还驱动 `mode_sel` |
| `[7:4]` | RW，0 | `o_axi_qos_rvs_awqos` | `rvs_awqos` |
| `[11:8]` | RW，0 | `o_axi_qos_engine_arqos` | `engine_arqos`，Engine 共用读地址口 |
| `[15:12]` | RW，0 | `o_axi_qos_engine_awqos` | `engine_awqos`，Engine 共用写地址口 |
| `[31:16]` | 保留，读零 | 无存储 | 写入忽略 |

例如写 `0xFFFF4321` 后读回 `0x00004321`，四路依次为 1、2、3、4。寄存器没有字节写使能，修改单个字段时应保留其余字段。表中 LOAD 读、STORE 写的说明还需考虑 Resizer 共用 Engine 出口。该寄存器只提供 QoS 值，外部如何仲裁由互连决定。

## 5.1.3 关键信号

| 信号或信号组 | 产生与消费关系 | 观察要点 |
| --- | --- | --- |
| `rvs_load_go/cmd/clken/done`、`rvs_resizer_go/cmd/clken/done` | Tile 0 对接 `u_load`、`u_resizer`。Tile 1～3 对应命令输出悬空，完成输入接 0 | Load 的 `clk_load` 由 `u_icg_load` 控制。Resizer 接 `core_clk_gated` 和自己的时钟使能输入 |
| `store_done[3:0]` | `u_store` 返回四个 Tile | Tile i 只接 `store_done[i]` |
| `tN_lock_done`、`tN_lock_done_physpipe`、`tN_release_done` | 四通道锁返回各 Tile | 申请完成先经一个寄存器，释放完成直接回接 |
| `tN_barrier_go`、`barrier_done` | 四路到达送 `u_barrier`，一个完成信号扇出至四个 Tile | `t0_dummy_out[0]` 接 `i_4core_4tile_sel`，具体选择编码由 Barrier 定义 |
| `t0_dummy_out[1]`、`tile_adder_pattern` | 接 `u_core_ps_interconnect.delay_en` 和同名加法模式输入 | 这两个控制都取自 Tile 0 |
| `tN_dummy_out[3]` | 限制本 Tile 的跨 Tile 同步信号传播范围 | 只影响部分目的 Tile，见 5.1.4 |
| `apb_psel_ct`、`m_pen`、`m_pwr` | 共同决定 QoS 读写 | 读在内部建立阶段采样，写在内部访问阶段提交 |
| `int_src[3:0]`、`err_intr` | 前者进 `u_rv_plic`，后者来自 `u_core_int_ctrl` | 两条独立路径，错误中断按 APB 域计时 |

## 5.1.4 关键算法与数据流

### 两组 AXI 的路由与 ID 处理

四路 Tile RVS 请求接 `u_rv_axi_4m3s` 的 M1～M4。S1 经缓冲和 `u_axi_pipe_rvs` 送到外部，S2、S3 分别接 PLIC 和 Debug Module。不能用外部 `rvs_arvalid` 的次数代替 Tile 发出的全部访问次数。

Engine 一侧，`u_engine_3m1s` 的 M1 读来自 Load、写来自 Store，M2 和 M3 分别接 Resizer 的 `rsz0_*`、`rsz1_*`。在互连接口处按以下规则拼接 ID。

1. M1 的 AR 与 AW 各用独立的 2 位请求计数器。发往互连的 5 位 ID 为 `{当前计数, 原 ID[2:0]}`。仅在该地址通道握手时加 1，计数按 0、1、2、3、0 回绕。M2、M3 的高两位固定为 0。
2. 返回互连前，7 位 `t_engine_rid` 和 `t_engine_bid` 保留 `[6:5]`、`[2:0]`，重建中间的 `[4:3]`。当 `[6:5]=00` 时填对应响应计数器的当前值，其余情况填 `00`。
3. 读响应计数只在上述高两位为零且 `t_engine_rvalid && t_engine_rready && t_engine_rlast` 时递增。写响应计数在高两位为零且 `t_engine_bvalid && t_engine_bready` 时递增。计数器均由 `per_rstn` 异步清零。

例如复位后，连续五次接受低三位均为 `101` 的 Load 读地址，M1 依次送出十进制 ID 5、13、21、29、5。读返回同一突发的非末拍不会推进读响应计数。此处按返回完成顺序重建两位，外部返回乱序时的适用约束需单独确认。

### 跨 Tile 同步与完成返回

设 `S[i]` 为 `tile_cross_sync_tilei`，`M[i]` 为 `ti_dummy_out[3]`。每个 `core_clk_gated` 上升沿把下表结果写入对应的 `sync_physpipe_tileitoj`。`per_rstn=0` 时 12 条有向链路均清零。

| 源 Tile i | 无条件采样 `S[i]` 的目的 Tile | 采样 `S[i] && !M[i]` 的目的 Tile |
| --- | --- | --- |
| 0 | 2 | 1、3 |
| 1 | 3 | 0、2 |
| 2 | 0 | 1、3 |
| 3 | 1 | 0、2 |

例如 Tile 0 同拍给出 `S[0]=1、M[0]=1`，沿后只有通往 Tile 2 的寄存器为 1。各 Tile 的 `from_ot0/1/2` 并非按源编号升序排列，Tile 0、1、2、3 对应的源顺序依次为 `(1,3,2)`、`(0,3,2)`、`(3,1,0)`、`(2,1,0)`。

### 错误事件的记录和上报

`u_core_int_ctrl` 采用 `BASE_ADDR=16'hC000`、`NO_SYNC_INSIDE=1`。位 0～3 接 Tile 0～3，位 4～8 依次接 Store、InnerBus、Load、Lock、Resizer。后五路在顶层各经过一个 `sync_pul` 从 `core_clk_gated` 域进入 `pclk_gated` 域。四路 Tile 直接进入本级控制器。

| 地址 | 用途 | 行为 |
| --- | --- | --- |
| `0xC000` | 清除 `[8:0]` | 写 1 生成一拍清除请求，下一上升沿作用于状态位，清除优先于同位新事件。读回 0 |
| `0xC004` | 屏蔽 `[8:0]` | 复位 `0x1FF`，1 表示屏蔽。写入更新屏蔽寄存器，当前沿判定仍用旧掩码 |
| `0xC008` | 状态 `[8:0]` | 事件置位后保持，屏蔽不阻止记录，读不清除。高 23 位读零 |

`int_go` 对当前九路事件与反相屏蔽值按位相与后归约或。它不读取累积状态，因此屏蔽期间记录的事件若已消失，单纯解除屏蔽不会补发中断。

## 5.1.5 关键状态机

`core_top` 没有统一的任务状态机。下图把 APB 桥中 `m_psel、m_pen、apb_pready` 的组合归纳为可观察阶段，便于对照波形。状态名只用于说明，RTL 用独立寄存器实现。

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> WSetup : 外部写建立
    WSetup --> WAccess : 外部写完成
    WAccess --> Idle : 内部提交且无新请求
    WAccess --> RSetup : 内部提交并接读建立
    WAccess --> WSetup : 内部提交并接写建立
    Idle --> RSetup : 外部读建立
    RSetup --> RAccess : 从块给出读数据
    RAccess --> Return : 桥锁存读数据
    Return --> Idle : 外部读完成
```

**图 5.1-2　APB 桥正常事务的阶段转换。** 建立和访问分别对应内部 `m_psel/m_pen=10` 和 `11`。读返回阶段内部片选已撤销，外部仍需按 `apb_pready` 完成握手。桥在外部片选为高的每个上升沿都采样方向、地址和写数据，等待时不能提前换地址。

**单项缓冲。** `sync_fifo_depth1` 在空时直接转发输入。若下游不接收而上游给出有效 A，当前沿把 A 保存下来，沿后向上游撤销 ready。满时输出保存的 A。下游恢复 ready 的当拍只取走 A，不能同时接受 B。下一拍缓冲重新为空，B 才能通过。复位清空占用状态，数据仅在 valid 有效时解释。

**中断脉宽。** 空闲时 `int_cnt=0`。若 P0 上升沿采到一次 `int_go=1`，沿后 `err_intr=1`。P1、P2、P3 后计数为 1、2、3。若 P4 没有新事件，沿后中断拉低。高电平期间的新事件不重新起算四拍。若 P4 恰有新事件，置位优先，计数清零且输出保持高。`core_top.v` 端口注释写作 `clk domain, 4 cycle pulse`，实际 `int_ctrl.int_o` 和计数器使用 `apb_clk_i=pclk_gated`，应按 **APB 门控时钟** 计数。

## 5.1.6 IP 调用与实例分工

下表按单个 `core_top` 统计直接实例。链接指向已有专题资料，实例名与连接以本章列出的 RTL 为准。

| 模块和实例 | 数量 | 在 Core 内的作用 |
| --- | ---: | --- |
| `tile_top`，`u0_tile_top` 至 `u3_tile_top` | 4 | `tile_id=0～3`，各自连接 RVS、调试、计算、存储和四条 Lane，见 [RISC-V](riscv.md) 与 [本地存储](mem_subsys.md) |
| `rv_plic_wrapper u_rv_plic`、`rv_debug_wrapper u_rv_debug` | 各 1 | 外部中断分发、JTAG 调试以及四路 hart 状态 |
| `rv_axi_4m3s u_rv_axi_4m3s`、`engine_3m1s_DW_axi u_engine_3m1s` | 各 1 | RVS 四入三出，Engine 三入一出，见 5.1.4 |
| `axi_pipe`，`u_axi_pipe_rvs`、`u_axi_pipe_engine` | 2 | 均为 `N=3`，Engine 四个 ID 宽度参数覆盖为 7。各含两级 `axi_fwd_all` 和五个深度为 2 的 `sync_fifo1` |
| `sync_fifo_depth1`，`u_sinc_fifo_depth1_{rvs,engine}_{ar,aw,w,r,b}`、`u_rs2ibus_pipe_ready` | 11 | 各 AXI 通道一份，另有一份 Resizer 包缓冲。实例名中 `sinc` 为源码拼写 |
| `hack_req_counter`，`u_arhack_counter`、`u_awhack_counter` | 2 | Load 读、Store 写地址握手计数 |
| `hack_rsp_counter`，`u_rhack_counter`、`u_bhack_counter` | 2 | Engine 读末拍、写响应握手计数 |
| `load u_load`、`store u_store`、`resizer u_resizer` | 各 1 | [Load/Store](load_store.md) 和 [Resizer](resizer.md) 共享 Engine 外部访存口 |
| `ibus_ptop u_ibus_top` | 1 | [InnerBus](innerbus.md) 与跨 Core 连接，`p_pkg_width=565`、`p_fifo_depth=4`、`p_fifo_pwidth=2`、`p_fifo_af_num=1` |
| `te_ps_interconnect u_core_ps_interconnect` | 1 | 四个 Tile 的 [TE](tensor_engine.md) 部分和互连 |
| `lock_4 u_lock4`、`barrier u_barrier` | 各 1 | [锁](lock_4.md) 的四通道操作与 [屏障](barrier.md) 同步 |
| `apb3_to_apb2 u_apb3_to_apb2`、`apb_1m13s u_apb_1m13s` | 各 1 | 外部等待控制、内部单主 13 从译码，参见 [APB 调试资料](apb_debug.md) |
| `core_top_regfile u_core_top_reg`、`pvt_wrapper u_tsensor` | 各 1 | QoS 配置及 [传感器](tv_sensor.md) 访问 |
| `int_ctrl u_core_int_ctrl`、`sync_pul u_{ibus,load,store,lock4,rz}_int_pulse` | 1、5 | Core 错误汇总及跨域脉冲。与 [Tile 中断资料](int_ctrl.md) 的地址、编号分开使用 |
| `core_rst_gen u_core_rst_gen`、`clk_gating_xh1 u_icg_load` | 各 1 | 产生分域复位与门控时钟，另为 Load 门控 |
| `CKMUX2D2BWP6T16P96CPDULVT u_dft_sclk_ckmux` | 非 FPGA 时 1 | 跨 Core 输入时钟选择。工艺单元内部时序依赖库模型 |

## 5.1.7 其他设计信息与验证

### 集成注意事项

- **修改 QoS 前检查地址通道。** 四路 QoS 不随 AR/AW 载荷入队。若外部 `VALID=1、READY=0` 期间对应字段被重写，停顿中的地址请求可能看到新值。建议让受影响的请求停止发出并排空地址流水，再完成配置。APB 与 AXI 之间的稳定性及跨域约束需在集成时检查。
- **检查 PVT 访问目标。** 非 FPGA 时 `rvs_arqos[0]` 直接驱动 `u_tsensor.mode_sel`。在 `pvt_wrapper` 的低 8 位局部地址 `0x00～0x40`，0 选 `psel_tvsensor`，1 选 `psel_pmro`。低 8 位大于 `0x40` 时选包装层寄存器。写 `0x4321` 会选 PMRO，改为 `0x4320` 会选温度传感器。FPGA 分支 `prdata` 固定为 0。
- **区分局部复位。** APB 复位会清除 QoS 和 Core 中断状态。仅复位计算域时不能据此推断 QoS 已清空。未映射页、地址别名和在途改写均应作为实现边界单独测试。

### 可复核的验证场景

以下为静态分析得到的检查点，本轮未执行仿真。“复现”表述当前连线的结果，相关设计意图仍待确认。

| 编号与章节 | 初态与激励 | 检查点 | 证据 |
| --- | --- | --- | --- |
| CT01 · 5.1.1 | 正常模式分别解除两域复位 | C2、C4、C20 及 P2、P10 检查相应复位与使能 | 静态推导 |
| CT02 · 5.1.1～2 | 清零后写 `0xA000=0xFFFF4321`，紧接着读 | 写 E1 外部完成、E2 更新，读 E3 取 `0x4321`，四路为 1、2、3、4 | 静态推导，已有字段测试 |
| CT03 · 5.1.2 | 写 `0xA100=0xABCD`，再写 `0xA004=0` | 读 `0xA000` 得 `0xABCD`，读 `0xA004` 得 0 | 别名复现 |
| CT04 · 5.1.2 | 保持 Tile 0 读数据为非零，读 `0xD000` | 13 路片选均低，桥采样默认的 S0 读数据 | 未映射页复现 |
| CT05 · 5.1.4 | 从零发五次低三位为 5 的 Load AR，中途插入反压 | M1 ID 依次为 5、13、21、29、5，停顿不计数。高两位为零的 R 仅在末拍握手后推进计数 | 静态推导 |
| CT06 · 5.1.3～4 | Tile 0 同步为 1，位 3 先置 1 后清 0 | 第一沿后仅 Tile 2 收到，第二沿后 Tile 1、2、3 都收到 | 静态推导 |
| CT07 · 5.1.5 | 单项缓冲空，输入 A、B，A 遇停顿 | 保持 A 至取走，取走沿不接收 B，下一拍才可接收 B | 静态推导 |
| CT08 · 5.1.4～5 | 复位后触发 Tile 0，事件撤销后写 `0xC004=0x1FE`，再触发一次 | 首次 `0xC008` 的位 0 置位但无脉冲，解除屏蔽不补发，第二次产生四个 APB 时钟周期高电平 | 静态推导 |
| CT09 · 5.1.5 | 已解除屏蔽，在 P0 和 P4 各给一次单拍事件 | P4 保持高且计数归零，无后续事件时 P8 后拉低 | 静态推导 |
| CT10 · 5.1.7 | 非 FPGA，分别写 `0x4321`、`0x4320` 后访问 `0xB000` | 先选 PMRO，再选温度传感器 | 连线复现 |
| CT11 · 5.1.7 | 让 RVS AR 停顿，其间重写低四位 | 同时观察 `rvs_arvalid`、`rvs_arready`、`rvs_arqos` 和 APB 提交沿，记录握手前是否改变 | 集成约束待确认 |

### 定位依据

路径相对远程 `Dubhe/design/rtl/`。本地专题链接用于补充设计背景。

| 定位 | 核对内容 |
| --- | --- |
| `../filelist/aicore_top.f:17`、`core_top/core_top.f`、`core_top/core_4_top.v:546～1127` | 文件清单、四核封装和环路。未把 `core_top_r90.v` 或 dummy 版本混入本章 |
| `core_top/core_top.v:1～287、423～511、930～2456` | ID 辅助模块、端口、参数、同步、QoS 与四个 Tile |
| `core_top/core_top.v:2499～3376、3377～4354、4355～4752` | InnerBus、搬运、部分和、两组 AXI、锁、Resizer、中断、APB 与屏障 |
| `rst_gen/core_rst_gen.v:17～101`、`common/areset_sync.v`、`common/int_ctrl.v:32～162` | 复位计数、同步释放、中断屏蔽及脉冲优先级 |
| `core_top/apb3_to_apb2.v:20～65`、`apb_1m13s/apb_1m13s.v:46～87`、`core_top/core_top_regfile.v:17～91` | APB 等待、默认读路由、地址掩码及寄存器读写 |
| `core_top/axi_pipe.v:26～34、462～642`、`common/sync_fifo_depth1.v`、`common/sync_fifo1.v` | 前向寄存器、各通道 FIFO 和反压 |
| `tile_top/tile_define.vh`、`common/common.vh`、`tensor/tensor_define.vh`、`inner_bus/ibus_ptop.v:1299～1532` | 宽度宏、页选宏、跨 Core 收发 |
| `tv_sensor/pvt_wrapper.v:55～58、98～124`、`tv_sensor/inno_pvt_wrapper.v:35～36` | 传感器与 PMRO 分流、FPGA 分支 |

原始寄存器表位于 `Dubhe/doc/spec/core_top/core_top_regfile.xlsx`。B5 的模块路径为占位符，H7～H10 的字段路径可由 `tb_top.u_core_top.u_core_top_reg.` 拼接 5.1.2 表内四个输出名及 `[3:0]` 得到，H11 无保留位路径。`Dubhe/verification/core_top/top/tb_top.sv` 有条件实例分支，使用反向访问前要确认所选分支。`Dubhe/verification/core_top/test/misc/core_sv_qos_test.svh:42～83` 已有两轮随机写与四路字段比对，未据此判定别名、反压、PVT 联动或回归结果。

## 5.1.8 小结

排查单 Core 的数据流时，先区分 Tile 自身的 RVS 请求与共享 Engine 请求，再沿各自的握手和完成信号追踪。排查配置问题时，先核对 APB 页选和内部提交沿，再检查 QoS 对地址通道及 PVT 的共同影响。排查错误上报时，应分别检查 `0xC008` 的事件记录、`0xC004` 的屏蔽位和 `pclk_gated` 域的 `err_intr` 波形。
