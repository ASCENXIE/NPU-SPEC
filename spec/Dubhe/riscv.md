# RISC-V 子系统与扩展指令

**资料范围**　`Dubhe/doc/spec/riscv/` 中的集成指南、ISA 表、RISC-V 寄存器表、NX27V 与 Andes Custom Extension 手册。集成指南描述 Dubhe 的实际配置；手册描述处理器可用能力，不能据此假定项目全部启用。

## 1. 处理器配置和启动

项目配置采用 Andes NX27V，指南列出单核、I/D cache、AXI 和 512 bit streaming port 配置。CPU 通过 AXI 访问外部存储和控制寄存器，通过 Andes 扩展的 streaming port 访问 share memory 与协处理器。时钟、复位和低功耗行为须按 SoC 集成时序处理：指南指出外部中断唤醒 WFI/deep sleep 后先恢复 memory/clock，再继续指令取数；低功耗支持取决于实现。

具体 cache 容量、debug module、地址窗口来自集成指南所列的 NX27V 配置，应与生成的配置文件和 RTL 参数核对。NX27V 数据手册和用户手册中未启用的可选单元不应写入系统规格。

## 2. Dispatch 与协处理器

扩展指令由 RISC-V 译码后进入 Dispatch。Dispatch 依据 opcode 和 tile mask 选择向量、Tensor、Resizer 等协处理器，传递固定宽度命令并用 valid/ready 握手；各模块通过 done/idle 状态反馈。指南描述协处理器命令为 256 bit，Dispatch 接收的指令包还包含 PC 等信息，两种宽度不能混为一谈。

协处理器处于 busy 时，Dispatch 可等待完成再发下一条。只有明确可中断的模块配置允许中断命令；不能假定多个模块命令会自动并行执行。检查某命令挂起时，依次查看 dispatch valid/ready、目标模块 busy、命令 done 和 Tile mask。

## 3. 同步与屏障

`SYNC` 的 `sync_ctrl` 为每个模块配置 enable/mask。启用时，硬件等待所选模块的完成状态，并在同步后清除相应 done 位；掩码位为 1 的模块参与等待。发 SYNC 前必须确认目标模块的完成状态定义及清除规则。

`BARRIER` 由 barrier_begin/end 控制模块接收请求并协调各 RISC-V；到 grant 前阻塞后续指令。它用于跨核/Tile 的软件同步，语义不同于等待本核某个协处理器。若某参与方未到达 barrier，其他参与方会持续等待。

## 4. Streaming Port 与 ACE

Streaming load/store 访问共享存储器，以 512 bit beat 为基本数据宽度，指令通过地址寄存器和增量/数据寄存器形成传输。未对齐或跨边界的数据会增加周期。手册描述的 load/store 延迟是处理器端延迟，不代表 AXI/SM 端到端延迟。ACE 用于扩展向量寄存器/自定义协处理器数据搬运；具体 intrinsic、寄存器和指令编码按 ISA 表与项目编译配置核对。

在连续搬运之前检查地址对齐、beat 大小、VLEN、寄存器类型及 bus latency。Streaming port 的忙状态会影响新命令发射；Barrier/Sync 也不会自动代替端口写响应确认。

## 5. 中断、调试与寄存器

指南把 NX27V 的中断送到 A53 GIC；wrapper 侧另列多个协处理器/异常中断输出。RISC-V debug 与 APB monitor 寄存器供状态检查。寄存器基址为 `0x00000400`，窗口结束于 `0x000004ff`；字段包含 WFI/deep-sleep、异常/中断设置、ACE 错误、各模块 lost mask、busy 与 profiling 状态。具体位号应以原始寄存器表为准，不从名称推断写一清零语义。

## 6. 与硬件联调

- 对照实际编译器支持的 ISA/ACE 配置，确认每条扩展指令编码及参数布局。
- 检查 Dispatch 的 opcode 解码、tile mask、valid/ready 与目标模块的命令宽度。
- 用 SYNC 等待指定 done；用 BARRIER 验证多参与方到达后才释放。
- 测量 streaming load/store 的对齐与跨界情形；分别检查处理器 beat 延迟和存储器响应。
- 让协处理器保持 busy 时观察 Dispatch 行为，并检查 done 是否被同步清除。
- 验证 WFI、外部中断、时钟恢复和 memory wake-up 的完整时序。

**来源限制。** Andes 手册是处理器参考资料，指南引用了特定 NX27V 配置。性能、可选指令和低功耗行为需以芯片集成参数及 RTL 验证。
