# NPU子系统详细设计方案

**版本号**　v0.4  
**时间**　2026.12.18

<!-- Word 原稿：NPU子系统详细设计方案-模板.docx。页眉为“XXX子模块详细设计方案”，页脚为自动页码。 -->
<!-- 本稿第一、二章依据 spec/Dubhe 中的设计资料整理；接口、参数及实现行为仍需结合 RTL 和集成配置核实。 -->

## 修改说明

| 版本号 | 修改日期 | 修改人 | 修改说明 |
| --- | --- | --- | --- |
| v0.4 | 2026.12.18 | | 根据 Dubhe 设计资料补全文档介绍与设计规格 |
| | | | |

## 目录

- [一、文档介绍](#sec-1)
    - [1.1 文档目的](#sec-1-1)
    - [1.2 参考文档](#sec-1-2)
    - [1.3 术语与缩略表](#sec-1-3)
- [二、设计规格](#sec-2)
- [三、参数列表](#sec-3)
- [四、总体结构介绍](#sec-4)
    - [4.1 模块划分](#sec-4-1)
        - [4.1.1 XX子模块](#sec-4-1-1)
        - [4.1.2 XX子模块](#sec-4-1-2)
        - [4.1.3 XX子模块](#sec-4-1-3)
        - [4.1.4 XX子模块](#sec-4-1-4)
    - [4.2 接口列表](#sec-4-2)
        - [4.2.1 信号列表](#sec-4-2-1)
        - [4.2.2 时序图](#sec-4-2-2)
- [五、子模块设计](#sec-5)
    - [5.1 XX模块](#sec-5-1)
        - [5.1.1 接口与时序](#sec-5-1-1)
        - [5.1.2 关键数据结构](#sec-5-1-2)
        - [5.1.3 关键信号](#sec-5-1-3)
        - [5.1.4 关键算法](#sec-5-1-4)
        - [5.1.5 关键状态机](#sec-5-1-5)
        - [5.1.6 IP调用](#sec-5-1-6)
        - [5.1.7 其他设计信息](#sec-5-1-7)
        - [5.1.8 小结](#sec-5-1-8)

## 图目录

- [图 1　XX子模块结构图示](#fig-1)
- [图 2　流水线图](#fig-2)

## 表目录

- [表 1　术语与缩略名](#tab-1)
- [表 2　XX子系统接口信号](#tab-2)
- [表 3　XX子模块接口信号](#tab-3)

<a id="sec-1"></a>

## 一、文档介绍

<a id="sec-1-1"></a>

### 1.1 文档目的

本文档描述 Dubhe NPU 子系统的组成、主要模块职责及设计规格，为系统集成、详细设计评审和验证提供依据。覆盖范围包括 RISC-V 控制与协处理器调度、Tile 计算单元、片上存储与数据互连、数据搬运、同步/中断以及调试和配置寄存器。

本方案根据 `spec/Dubhe/` 中整理的设计说明、寄存器表及接口资料编写。文档资料反映设计意图；端口细节、参数覆盖、地址译码及实际例化关系应在后续章节结合工程 RTL 和 SoC 集成配置确认。资料中明确存在差异或空缺的内容会保留为待核对项，不据此推定实现行为。

<a id="sec-1-2"></a>

### 1.2 参考文档

以下文档位于仓库 `spec/Dubhe/`，内容为对 Dubhe 原始设计说明、寄存器表或 RTL 片段的阅读整理。原始资料名称及已知版本记录在各文档开头；表中列出与本方案直接相关的主题。

| 文档 | 参考主题 |
| --- | --- |
| [riscv.md](Dubhe/riscv.md) | RISC-V 配置、Dispatch、扩展指令、SYNC 与 BARRIER |
| [tensor_engine.md](Dubhe/tensor_engine.md) | Tensor Engine/CIM 卷积数据流、Feature Buffer、权重及结果处理 |
| [vector.md](Dubhe/vector.md) | Vector 组织、命令、Streaming Port 与完成同步 |
| [pu.md](Dubhe/pu.md) | 池化单元的张量组织、扫描与量化 |
| [nl.md](Dubhe/nl.md) | 非线性运算单元的命令、查表及寄存器 |
| [resizer.md](Dubhe/resizer.md) | 图像缩放、格式转换、GM/SM 数据路径 |
| [load_store.md](Dubhe/load_store.md) | Load/Store DMA、Tile 间分发、压缩与完成条件 |
| [mem_subsys.md](Dubhe/mem_subsys.md) | Tile 本地存储组织、端口、地址映射及冲突诊断 |
| [innerbus.md](Dubhe/innerbus.md) | Core 内 Lane/Ring 互连、跨 Core 通路及异步 FIFO |
| [lock_4.md](Dubhe/lock_4.md) | 四通道共享资源锁、仲裁和寄存器 |
| [barrier.md](Dubhe/barrier.md) | Tile/Core `go_hold` 状态寄存器定义 |
| [int_ctrl.md](Dubhe/int_ctrl.md) | Tile 中断源、状态和控制寄存器 |
| [apb_debug.md](Dubhe/apb_debug.md) | Core/Tile 两级 APB 调试访问结构与地址规划 |
| [core_top.md](Dubhe/core_top.md) | Core 顶层 AXI QoS 配置寄存器 |
| [tv_sensor.md](Dubhe/tv_sensor.md) | 温度传感器采样与 BIST 寄存器 |
| [cim_array.md](Dubhe/cim_array.md) | CIM 目录中 `reg_staller` 缓冲 RTL 的阅读记录；不作为 CIM 阵列规格 |

<a id="sec-1-3"></a>

### 1.3 术语与缩略表

<a id="tab-1"></a>

**表 1　术语与缩略名**

| 缩略名 | 全名 | 中文说明 |
| --- | --- | --- |
| NPU | Neural Processing Unit | 神经网络处理器；本文所述 Dubhe 加速器子系统 |
| Core | AI Core | NPU 内的处理核心，含本地控制、Tile 及相关数据通路 |
| Tile | Processing Tile | Core 内的计算/存储分区；设计资料描述每 Core 4 个 Tile |
| RV / RISC-V | RISC-V Processor | 负责指令执行、命令发射及控制的处理器 |
| Dispatch | Instruction Dispatch | 将扩展指令解码并分发至目标协处理器的单元 |
| TE | Tensor Engine | 张量/卷积计算引擎；使用 CIM MACRO 执行乘加计算 |
| CIM | Compute-in-Memory | 存算一体计算阵列；本目录资料不足以单独确定阵列完整规格 |
| MACRO | Compute Macro | TE 中的计算宏单元；资料描述 4 Tile、每 Tile 4 个 MACRO |
| VPU / Vector | Vector Processing Unit | 向量处理单元，面向多个 Tile 执行向量运算及相关数据操作 |
| PU | Pooling Unit | 池化单元，执行窗口扫描及池化/量化处理 |
| NL | Non-Linear Unit | 非线性运算单元，按命令执行激活等查表/非线性处理 |
| Resizer | Image Resizer | 图像缩放及格式转换单元，可将结果写回 GM 或送入 SM |
| SM | Shared Memory | 片上共享/本地存储；资料描述每 Tile 具有 8 MiB 本地存储 |
| GM | Global Memory | 通过外部存储接口访问的全局存储器（如 DDR） |
| Lane | — | InnerBus 上承载数据与控制侧带信息的单向通路 |
| DMA | Direct Memory Access | 直接存储器访问；负责在 GM、SM、Tile 及计算单元间搬运数据 |
| AXI | Advanced eXtensible Interface | 片上/外部存储器访问所用的总线协议 |
| APB | Advanced Peripheral Bus | 调试及控制寄存器访问总线 |
| SYNC | Synchronization | 按完成状态/掩码等待协处理器或数据通路任务完成的同步操作 |
| BARRIER | Barrier Synchronization | 协调多个 Core/Tile 参与方到达后再释放的屏障同步 |
| QoS | Quality of Service | AXI 请求服务质量配置字段 |
| BIST | Built-In Self-Test | 内建自测试；温度传感器资料中的自检控制与状态 |
| SRAM | Static Random Access Memory | 静态随机访问存储器 |

<a id="sec-2"></a>

## 二、设计规格

Dubhe NPU 的资料按 Core、Tile 两级组织。互连及数据搬运资料描述系统包含 4 个 Core，每个 Core 内有 4 个 Tile；因此系统级 Tile 数为 16。Tile 是计算与本地存储的基本分区，Core 级单元负责指令控制、数据搬运和跨 Tile/外部接口协同。以下数量按资料所述的逻辑组织汇总，不代表已由 RTL 层次逐一核实的综合网表实例数。

| 层级/模块 | 资料所述数量 | 主要职责 |
| --- | --- | --- |
| AI Core | 4 个 | 承载本地 RISC-V 控制、4 个 Tile、Core 级互连与数据搬运单元，并提供通往系统存储和其他 Core 的通路。 |
| Tile | 每 Core 4 个，共 16 个 | 承载分块计算与本地存储；按 Tile ID 参与命令掩码、数据分发、完成状态和同步。 |
| RISC-V 控制处理器与 Dispatch | 每个 Core 的控制路径；处理器配置资料描述 NX27V 单核配置 | 执行控制指令；Dispatch 解码扩展命令，按 opcode/tile mask 选择协处理器，并通过握手和完成状态协调命令。实际处理器封装及每 Core 例化关系以集成 RTL 为准。 |
| Tensor Engine / CIM | TE 资料描述 4 Tile、每 Tile 4 个 MACRO，共 16 个 MACRO；系统级复制层级待 RTL 确认 | 从 SM 获取特征数据，装载权重和 bias，驱动 CIM 卷积计算，汇总 partial sum 并将结果写回 SM。 |
| Vector 单元 | 面向系统 16 个 Tile | 执行向量协处理命令，并通过共享存储、向量寄存器及 Streaming Port 数据通路完成向量数据处理。 |
| PU 池化单元 | 按 Tile 配置；设计资料围绕 4 Tile 并行组织 | 对输入张量按窗口和步长扫描，执行池化并按配置完成输出量化/存储。 |
| NL 非线性单元 | 按 Tile 配置 | 按命令对 Tile 数据执行非线性处理；资料包含查表装载与运算控制。 |
| 每 Tile 本地存储（SM） | 16 份逻辑本地存储，每份资料标称 8 MiB | 为 Tile/协处理器提供片上数据暂存；支持通用宽数据通路以及 TE 所需的窄写入通路。具体 Bank 映射和端口配置存在版本差异，详见存储子系统设计。 |
| Load / Store | 每 Core 各 1 个 Load 和 1 个 Store | Load 从 AXI/存储源取数并经 Tile Bus/InnerBus 分发；Store 汇集 Tile 数据并经 AXI 写出，处理压缩/旁路和写响应完成反馈。 |
| Resizer | 每 Core 1 个 | 从 GM 读取图像，执行缩放、插值、补边及格式转换；结果写 GM 或经 InnerBus 写入本 Core 的 SM。 |
| InnerBus | 每 Core 4 条 Lane；另有 Core 间环形互连 | 在 Tile、Load、Store、Resizer 等节点间传递数据包；支持多播路由及跨 Core 时钟域传输。 |
| LOCK_4 | Core 级共享单元，为 4 个 Tile 通道提供仲裁 | 管理多个 Tile 对共享资源的申请、授权和释放，减少并发访问冲突。 |
| SYNC / BARRIER | Core/Tile 级控制路径；状态寄存器按 4 个 Tile 和 4 个 Core 编号 | SYNC 等待所选模块或数据通路完成；BARRIER 协调多个参与方同步。二者等待范围和释放条件不同。 |
| 中断、调试与控制寄存器 | Core 级及 Tile 级分布式寄存器块 | 汇集模块中断/状态；通过 APB 分级译码访问调试快照和配置寄存器。Core 顶层还包含 QoS 配置，另有温度传感器采样/BIST 寄存器接口。 |

**规格边界。** 上述为设计资料可支持的逻辑模块及数量摘要。`mem_subsys.md` 中不同版本对 Bank 地址映射和存储组数有差异；`cim_array.md` 仅记录一个带反压的缓冲 RTL 片段，不能据此补定 CIM 阵列规模；若干寄存器资料的地址、字段或层次路径也注明待 RTL 核对。参数、接口位宽、精确时序和复位行为在后续章节中按具体模块说明，并以工程实现确认结果为准。

<a id="sec-3"></a>

## 三、参数列表

> 列出可参数化的设计变量并说明各自的定义。

<a id="sec-4"></a>

## 四、总体结构介绍

<a id="sec-4-1"></a>

### 4.1 模块划分

> 绘制整体框图，详细展示当前子系统的内部组件、互连接口和连接方式。相邻子系统用方框表示。标出与外部子系统连接的信号。信号较多时可按功能分组，在 [4.2 节](#sec-4-2) 展开每组信号。

如图 1 所示，XX 子系统包含 XX、XX 和 XX 子模块。

<a id="fig-1"></a>

![XX子模块结构图占位图](assets/npu-template-example.png)

**图 1　XX子模块结构图示**

> 将子系统微架构与流水级对应起来，标明各级处理的数据及级间传递关系。

<a id="fig-2"></a>

![流水线图占位图](assets/npu-template-example.png)

**图 2　流水线图**

<a id="sec-4-1-1"></a>

#### 4.1.1 XX子模块

> 简述第一个子模块的功能。

<a id="sec-4-1-2"></a>

#### 4.1.2 XX子模块

> 简述第二个子模块的功能。

<a id="sec-4-1-3"></a>

#### 4.1.3 XX子模块

> 简述第三个子模块的功能。

<a id="sec-4-1-4"></a>

#### 4.1.4 XX子模块

> 简述第四个子模块的功能。

<a id="sec-4-2"></a>

### 4.2 接口列表

<a id="sec-4-2-1"></a>

#### 4.2.1 信号列表

> 按接口类型、互连模块和功能组整理信号。对控制信号注明电平或脉冲类型以及有效条件。以下分组和信号为模板示例。

<a id="tab-2"></a>

**表 2　XX子系统接口信号**

| 信号名称 | 说明 | 位宽（bit） | 传输方向 | 备注 |
| --- | --- | --- | --- | --- |
| **Clock reset 相关** | | | | |
| `clk_i` | 输入时钟 | 1 | input | |
| | | 1 | input | |
| **IDU交互XX功能组** | | | | |
| | | | | |
| **IDU交互XX功能组** | | | | |
| | | | | |
| **RTU交互XX功能组** | | | | |
| | | | | |
| **RTU交互XX功能组** | | | | |
| | | | | |
| **MISC相关** | | | | |
| | | | | |

<a id="sec-4-2-2"></a>

#### 4.2.2 时序图

> 对涉及多重握手的交互信号绘制时序图，说明各信号的配合关系。AHB 等采用固定协议的接口可省略通用协议时序图。

<a id="sec-5"></a>

## 五、子模块设计

<!-- 每个子模块复制一组 5.x 节及其八个小节，按 5.1、5.2、5.3 的顺序编号。 -->

<a id="sec-5-1"></a>

### 5.1 XX模块

> 绘制本模块的结构框图。详细展示内部组件、互连接口和连接方式，用方框表示相邻模块。接口信号较多时按功能分组，在 [5.1.1 节](#sec-5-1-1) 列出各组信号。

<a id="sec-5-1-1"></a>

#### 5.1.1 接口与时序

<a id="tab-3"></a>

**表 3　XX子模块接口信号**

| 信号名称 | 说明 | 位宽（bit） | 传输方向 | 备注 |
| --- | --- | --- | --- | --- |
| **XX交互YY功能组** | | | | |
| | | | | |
| | | | | |
| | | | | |
| | | | | |
| **XX交互YY功能组** | | | | |
| | | | | |
| | | | | |
| | | | | |

> 说明各组接口的时序关系，必要时配时序图。

<a id="sec-5-1-2"></a>

#### 5.1.2 关键数据结构

> 说明数据结构及各字段的含义。例如，逐项解释发射队列（issue queue）中每个表项（entry）的字段。可使用文字或代码片段。

<a id="sec-5-1-3"></a>

#### 5.1.3 关键信号

> 说明参与关键算法的信号及其作用。例如，加载队列的读写信号、发射队列的唤醒与选择信号、一级数据缓存（L1D）的替换控制信号。

<a id="sec-5-1-4"></a>

#### 5.1.4 关键算法

> 用文字或伪代码描述关键算法。例如，加载队列如何读写、发射队列如何唤醒并选择表项、L1D 如何选择替换对象。

<a id="sec-5-1-5"></a>

#### 5.1.5 关键状态机

> 绘制状态转移图，详细说明各状态的处理流程和转移条件。

<a id="sec-5-1-6"></a>

#### 5.1.6 IP调用

> 列出本模块调用的 IP，说明每个 IP 的用途。例如，说明 L1D 使用了哪些 IP。

<a id="sec-5-1-7"></a>

#### 5.1.7 其他设计信息

> 补充前述小节未涵盖的设计信息。

<a id="sec-5-1-8"></a>

#### 5.1.8 小结

<!-- 概括本模块的功能和设计要点。 -->
