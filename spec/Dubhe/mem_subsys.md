# MEM_SUBSYS 片上存储子系统

**资料范围**　`Dubhe/doc/spec/mem_subsys/` 下的 `mem_subsys_spec.docx`、`mem_subsys_spec2.docx`、`mem_subsys_spec2.pdf`（6 页）和 `sm_apb_reg.xlsx`（Sheet1，53 行）。下文将这三份设计材料简称为旧版、Word 版和 PDF 版。两份 spec2 内容有差异，文件名不能确定哪份与现有 RTL 一致。

**设计要点。** 每个 Tile 的本地存储容量为 8 MiB。通用数据通路宽 512 bit，17 位地址每递增 1 代表 64 B。两份 spec2 均描述 32 个 bank、四路通用读写和两个供 TE 使用的 128 bit 写口。两版对普通地址如何分配到 bank 的定义不同，详见第 3 节。本文未核对项目 RTL，波形均为原文截图。

## 1. SRAM 组织和物理布局

| 项目 | 旧版 | PDF 版 | Word 版 |
| --- | --- | --- | --- |
| bank 数 × 每 bank 容量 | 64 × 128 KiB | 32 × 256 KiB | 32 × 256 KiB |
| 单颗 SRAM 宽度 × 深度 | 64 bit × 2048 | 64 bit × 4096 | 128 bit × 4096 |
| 按位数计算的单颗容量 | 16 KiB | 32 KiB | 64 KiB，原文写 32 KB |
| 每 bank 并联颗数 | 8 | 8 | 4 |
| 按 bank 组织推算的总颗数 | 512 | 256 | 128，原文开头仍写 8 × 32 |
| 512 bit 字地址 | 6 位选 bank，11 位选行 | 5 位选 bank，12 位选行 | 5 位选 bank，12 位选行 |

上述三种配置按表中宽度、深度和每 bank 颗数计算，容量均为 `2^17 × 64 B = 8 MiB`。Word 版的单颗容量和总颗数按其位宽推算单列，不能同时采用文中相互矛盾的数值。

![两版 Word 共用的 SRAM 阵列图](assets/mem_subsys/bank-layout.png)

**图 1　旧版阵列图。** 每行并排放置 SRAM0–7，底部标注 bank62 和 bank63。该图在两份 Word 中相同，PDF 第 1 页也沿用此图。图示与旧版的 64 bank 一致，不能据此认定 spec2 仍有 64 个 bank。

<details>
<summary>展开旧版各 Tile 的本地 bank 编号及 DLM 端口</summary>

![旧版 Tile0–15 与各自的 bank0–63](assets/mem_subsys/tile-banks-v1.png)

**图 2　按 Tile 划分的本地地址空间。** 每列为一个 Tile，各列均从 bank0 编到 bank63。旧版的 `lm0` 至 `lm3` 各有 `raddr[16:0]`、`ren`、`rdata[511:0]`、`rvalid`、`waddr[16:0]`、`wen`、`wdata[511:0]`。

旧版还列出连接 RISC-V DLM 的 `dlm_cs`、`dlm_byte_we[7:0]`、`dlm_addr[13:0]`、`dlm_wdata[63:0]`、`dlm_rdata[63:0]`。该端口按字节访问 bank63，地址由 11 位 SRAM 行地址和 3 位字节偏移组成，覆盖 16 KiB。两份 spec2 均将 bank63 特殊端口的说明划除，后文仍有 DLM 拆分到各 group 的 memory0 的描述。新设计是否保留 DLM 及其地址范围需核对。

</details>

![SRAM、FBUF 与 CIM 的物理位置示意](assets/mem_subsys/floorplan.png)

**图 3　物理布局。** 左侧标出 8 MiB SRAM 阵列，右侧为 FBUF 和 CIM。原文要求同一 mem_group 内的 SRAM 在物理上相邻。图中的图形数量不用于推算宏实例数。

## 2. 接口和时序

### 2.1 功能端口

方向相对 MEM_SUBSYS。`n` 为 0–3，`m` 为 4 或 5。表中写使能的行为按 spec2 的接口说明和波形分别记录。

| 端口 | 方向 | 每路位宽 | 定义 |
| --- | --- | ---: | --- |
| `sm{n}_raddr` | 输入 | 17 | 通用读地址，单位 64 B |
| `sm{n}_re` | 输入 | 1 | 读使能，高有效 |
| `sm{n}_rdata` | 输出 | 512 | 读数据 |
| `sm{n}_rvalid` | 输出 | 1 | 读数据有效 |
| `sm{n}_waddr` | 输入 | 17 | 通用写地址，单位 64 B |
| `sm{n}_we` | 输入 | 1 | 通用写使能，高有效 |
| `sm{n}_wdata` | 输入 | 512 | 通用写数据 |
| `sm{m}_waddr` | 输入 | 17 | TE 窄写目标字地址 |
| `sm{m}_we` | 输入 | 4 | 每位对应 512 bit 字中的一个 128 bit 分片 |
| `sm{m}_wdata` | 输入 | 128 | TE 单次写入的结果 |

SM0–3 可在 bank 无冲突时并行访问。SM4、SM5 让 TE 不必先积累完整的 512 bit 结果。接口表未定义窄写使能极性，也没有说明两个窄写口同时访问同一分片时的优先级。

Word 版另列 APB 调试口。1 位输入为 `i_pclk`、`i_prstn`、`i_psel`、`i_pwr`，32 位输入为 `I_paddr`、`I_pwdata`，32 位输出为 `o_prdata`。这里保留原表大小写。接口表未列出 APB 使能、应答及错误信号，不能据此补定完整总线协议。

### 2.2 读时序

![读地址 A0 至 A6 和返回数据的时序示意](assets/mem_subsys/read-diagram.png)

**图 4　读请求和返回顺序。** 两批请求之间有空拍，A0–A3 对应 D0–D3，随后 A4 对应 D4。示意图返回侧的信号写作 `sm_re1`，接口表采用 `sm_rvalid`。判读具体延迟时需区分示意图与下方原文波形。

![Word 版 SM2 读使能和返回有效信号](assets/mem_subsys/read-wave.png)

**图 5　SM2 读延迟。** Word 版明确写出 6 个周期，图中 `sm2_re` 与 `sm2_rvalid` 的上升沿相距 6 个时钟周期。图 4 中 A0 到 D0 的位置看起来相距约 5 拍。验证时应明确从哪个采样沿计数，并检查空拍是否按相同延迟传播。

### 2.3 TE 窄写时序

![SM4、SM5 的写使能与 SRAM 片选波形](assets/mem_subsys/write-wave.png)

**图 6　写入分片和片选。** Word 版给出的 3 周期延迟从 `we` 到 SRAM 的 `cs_n`。原图出现 `sm4_we = 0x7`，随后又出现 `sm4_we = 0xB` 与 `sm5_we = 0x7`。这两个值各有一位为 0，单凭波形不能确定是低有效分片选择还是其他掩码约定。应结合写数据和最终 SRAM 内容核对。

## 3. 地址映射

令 `A` 为外部引擎或 RV 使用的 17 位 **512 bit 字地址**，`b` 为 bank 编号，`r` 为 bank 内行号。两份 spec2 的行深均按 4096 计算。输入若为字节地址，先在 Tile 本地地址空间内分离低 6 位字节偏移。

### 3.1 Word 版按 bank 连续排列

![Word 版地址表起始行](assets/mem_subsys/banks-docx.png)

**图 7　相邻 bank 的起始字地址相差 4096。** 第 0 行从左到右为 0、4096、8192、12288 等。表格窄列中的数字会自动换行。先走完当前 bank 的 4096 个地址，再进入下一个 bank。

```text
b = A[16:12]
r = A[11:0]
A = b × 4096 + r
```

### 3.2 PDF 版按四个 bank 交错

![PDF 第 4 页的四路交错地址表](assets/mem_subsys/pdf-04.png)

**图 8　相邻字地址先在四个 bank 间轮转。** 地址 0、1、2、3 分别指向 bank0–3 的第 0 行，地址 4 回到 bank0 的第 1 行。地址 16384 才进入 bank4。以下 `floor` 表示向下取整。

```text
b = {A[16:14], A[1:0]}
r = A[13:2]
A = floor(b / 4) × 16384 + r × 4 + (b mod 4)
```

### 3.3 Word 版 Tensor 地址重排

![16 位与 32 位 Tensor 的地址位拼接规则](assets/mem_subsys/tensor-address.png)

**图 9　按元素位宽重排地址。** 原文要求编译器将 16 位 Tensor 分布到相邻两个 bank，32 位 Tensor 分布到相邻四个 bank，同组分片使用相同的 SRAM 行偏移。按原文位拼接后，再使用第 3.1 节的连续译码。

```text
A16[16:0] = {A[16:13], A[0],   A[12:1]}
A32[16:0] = {A[16:14], A[1:0], A[13:2]}
```

**由公式可得，Word 版 32 位重排后再连续译码，与 PDF 版四路交错译码完全等价。** 两者不能在同一条路径上未经确认就重复执行。PDF 未明确说明交错译码是否限于 32 位 Tensor。

| 输入字地址 A | Word 普通访问 (b, r) | Word 16 位重排 (b, r) | Word 32 位重排或 PDF (b, r) |
| --- | --- | --- | --- |
| `0x00001` | (0, 1) | (1, 0) | (1, 0) |
| `0x00004` | (0, 4) | (0, 2) | (0, 1) |
| `0x01000` | (1, 0) | (0, 2048) | (0, 1024) |
| `0x10009` | (16, 9) | (17, 4) | (17, 2) |

图 6 中地址 `0x10009` 后可见 `cs_n_mem[17]` 拉低。仅观察 bank17 仍无法区分 16 位和 32 位重排，需同时观察 bank 内地址是 4 还是 2，并确认波形中的地址取自重排前还是重排后。

对全部 131,072 个字地址逐一计算，各套公式均能一一覆盖 `32 × 4096` 个位置并逆向恢复原地址。该检查验证公式的内部一致性，实际模式选择仍需与 RTL 比对。

## 4. Mem Group 层次与冲突处理

![Word 版四组 mem_group 和通道选择逻辑](assets/mem_subsys/group-docx.png)

**图 10　Word 版结构。** 左侧四路写通道和四路读通道进入选择及冲突检测逻辑，右侧连接 SRAM。图示为 `×4 MEM GROUP`，与每组 128 bit、四组拼接成 512 bit 的计算一致。图内仍标有 `×64`，正文又保留“8 个 group 提供 512 bit”的描述，尚不能据此确定实例数。

![PDF 第 5 页八组 mem_group 结构](assets/mem_subsys/pdf-05.png)

**图 11　PDF 版结构。** 图中标注 `×8 MEM GROUP`，每组 64 bit 可合成 512 bit。但若每组仍含 64 颗 SRAM，合计 512 颗，与该 PDF 第 1 页的 256 颗有差异。版图上的分组数和每组实际 SRAM 数需分别确认。

设计材料明确给出固定优先顺序。写优先于读，channel0 最高，channel3 最低。原文称没有 arbitration，同时说明通道选择逻辑检测冲突并报错。没有给出轮询、自动重试或失败请求的返回规则。对同一 bank 并发访问时，需要同时核对获选通道、数据是否写入、读有效信号及冲突计数。

## 5. SM 的 APB 诊断寄存器

`sm_apb_reg.xlsx` 的 Sheet1 给出 32 位寄存器，`base_addr = 0x500`，`end_addr = 0x53C`。以下地址仅按该表基址加偏移计算。17 个命名寄存器共 44 个有效字段，均复位为零。**偏移 0x0A 有地址重叠风险，表中照录，不能直接用于生成访问代码。**

### 5.1 通道冲突

| 偏移 | 地址 | 寄存器 | 类型 | 字段与用途 |
| --- | --- | --- | --- | --- |
| 0x00 | 0x500 | `REG_RW_CONFLICT_CNT` | RO | `rw0_conflict_cnt[7:0]`、`rw1_conflict_cnt[15:8]`、`rw2_conflict_cnt[23:16]`、`rw3_conflict_cnt[31:24]` |
| 0x04 | 0x504 | `REG_RW_CONFLICT_CLR` | RW | `bank_rw_conflict_clr[3:0]`，清通道冲突计数，位 31–4 保留 |
| 0x08 | 0x508 | `REG_RW0_CONFLICT_BANK_NUM` | RO | `rw0_conflict_bank[31:0]` |
| 0x0A | 0x50A | `REG_RW1_CONFLICT_BANK_NUM` | RO | `rw1_conflict_bank[31:0]` |
| 0x0C | 0x50C | `REG_RW2_CONFLICT_BANK_NUM` | RO | `rw2_conflict_bank[31:0]` |
| 0x10 | 0x510 | `REG_RW3_CONFLICT_BANK_NUM` | RO | `rw3_conflict_bank[31:0]` |

按字节偏移解释，`0x50A–0x50D` 同时与相邻两个 32 位寄存器的范围相交。原表仅说明后四个字段指示各通道发生冲突的 bank，未写明是位图还是编码值，也未说明何时更新或清除。四个通道的计数器不能直接推定覆盖 SM4、SM5 两个窄写口。

### 5.2 Bank 冲突计数

每个寄存器按从低到高四个字节放置 4 个计数器，访问均为 RO。字段名在各寄存器内重复使用 `bank0_conflict_cnt` 至 `bank3_conflict_cnt`。下表用后门路径中的全局 bank 编号消除歧义。

| 偏移 | 地址 | 寄存器 | [7:0] | [15:8] | [23:16] | [31:24] |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| 0x14 | 0x514 | `REG_BANKQ0_CONFLICT_CNT` | 0 | 1 | 2 | 3 |
| 0x18 | 0x518 | `REG_BANKQ1_CONFLICT_CNT` | 4 | 5 | 6 | 7 |
| 0x1C | 0x51C | `REG_BANKQ2_CONFLICT_CNT` | 8 | 9 | 10 | 11 |
| 0x20 | 0x520 | `REG_BANKQ3_CONFLICT_CNT` | 12 | 13 | 14 | 15 |
| 0x24 | 0x524 | `REG_BANKQ4_CONFLICT_CNT` | 16 | 17 | 18 | 19 |
| 0x28 | 0x528 | `REG_BANKQ5_CONFLICT_CNT` | 20 | 21 | 22 | 23 |
| 0x2C | 0x52C | `REG_BANKQ6_CONFLICT_CNT` | 24 | 25 | 26 | 27 |
| 0x30 | 0x530 | `REG_BANKQ7_CONFLICT_CNT` | 28 | 29 | 30 | 31 |

第 45–48 行的描述重复写成 bank24–27，字段后门路径却指向 `bank28_conflict_counter` 至 `bank31_conflict_counter`。上表按后门路径列为 28–31，需与地址译码核对。举例来说，按此解释，bank30 对应 `0x530[23:16]`。

### 5.3 清除、中断及验证路径

| 偏移 | 地址 | 寄存器 | 类型 | 字段与用途 |
| --- | --- | --- | --- | --- |
| 0x34 | 0x534 | `REG_BANK_CONFLICT_CLR` | RW | `bank_conflict_clr[31:0]`，清 bank 冲突计数 |
| 0x38 | 0x538 | `REG_CONFLICT_INT_MASK` | RW | `conflict_int_mask[0]`，冲突中断屏蔽，位 31–1 保留 |
| 0x3C | 0x53C | `REG_CONFLICT_INT_CLEAR` | WC | `conflict_int_clr[0]`，冲突中断清除，位 31–1 保留 |

通道和 bank 的计数清除寄存器在表中均为 RW，只有中断清除标记为 WC。原表未说明计数器溢出后回绕还是饱和、计数清除的有效电平和持续时间，以及屏蔽和中断清除的有效写值。

- 表头 `backdoor_hier` 为 `test_bench.test_chip.reg`。字段实际给出的层次另以 `harness.u_mem_sys` 开头。
- 各计数及冲突 bank 信号的共同前缀为 `harness.u_mem_sys.gen_mem_group[0].grp.u_mem_group.`，例如 `rw0_conflict_counter[7:0]`、`bank30_conflict_counter[7:0]`。仅列出 group 0，不能据此确认其他组的统计如何汇总。
- 中断屏蔽和清除分别指向 `harness.u_mem_sys.conflict_int_mask[0:0]` 和 `harness.u_mem_sys.conflict_int_clear[0:0]`。另见 [INT_CTRL](int_ctrl.md) 中 SM 对应的位 5，具体连线尚待核实。

## 6. 建议优先验证的边界

1. **容量与层次。** 对照实际 SRAM 宏位宽、深度、bank 数和 group 数重新计算容量。分别检查旧版 bank63 特殊端口、Word 版四组图和 PDF 版八组图与当前集成的关系。
2. **地址重排。** 对普通、16 位和 32 位访问分别输入第 3 节的测试地址，比较选中的 bank、行地址与对应片选。额外检查 `0x00FFF → 0x01000`、`0x03FFF → 0x04000` 及末地址 `0x1FFFF`。
3. **读写冲突。** 先进行四路不同 bank 读写，再构造同 bank 不同行、同 bank 同行及读写同址请求。记录各通道和各 bank 的计数增量，确认冲突按事件、周期还是未获选请求计数。
4. **窄写保留。** 预置四个可区分的 128 bit 分片，分别驱动 SM4、SM5，读回整字，检查未选分片是否保留。再检查窄写之间及窄写与整字写相遇时的优先级。
5. **调试窗口。** 先核对 `0x50A` 的实际译码，再验证四个通道的冲突记录。单独触发 bank24 与 bank28 的冲突以区分 Q6、Q7，分别测试计数清除和中断清除。

## 附录　原文与截图索引

旧版 DOCX 的压缩目录偏移与本地文件头不一致。读取时在远程内存中为正文压缩流补回一个缺失的回车字节，解压后正文长度及 CRC 与原目录记录一致。旧版独有的地址图通过 CRC 校验。两份 Word 共用的阵列图和物理布局图使用相同的 PNG、SVG 校验值，截图各保留一份。原文件未修改。

<details>
<summary>展开 PDF 其余页面，核对容量、接口和布局</summary>

![PDF 第 1 页，容量与通用读口](assets/mem_subsys/pdf-01.png)

**第 1 页。** 正文的 32 bank 与图中的 bank62、bank63 并存。图下带删除线的是原 bank63 专用 DLM 描述。

![PDF 第 2 页，通用写口和 TE 窄写口](assets/mem_subsys/pdf-02.png)

**第 2 页。** 黄色区域前四组为整字写，后两组红字为 4 位写使能和 128 bit 数据的 TE 写端口。

![PDF 第 3 页，读时序与地址交错公式](assets/mem_subsys/pdf-03.png)

**第 3 页。** 上部为连续读示意图，中部明确用地址高三位与低两位选择 bank。第 4、5 页见正文图 8、图 11。

![PDF 第 6 页，SRAM 与 CIM 布局](assets/mem_subsys/pdf-06.png)

**第 6 页。** 与图 3 对照可见 SRAM 区和计算区的相对位置。

</details>

<details>
<summary>展开寄存器表逐行读取截图</summary>

![Sheet1 第 1–30 行，表头、通道及部分 bank 计数](assets/mem_subsys/apb-rows-01-30.png)

**第 1–30 行。** 按非空单元格顺序展示。第 14 行可核对 `0x0A` 的原始偏移。

![Sheet1 第 31–53 行，后续 bank 计数及中断](assets/mem_subsys/apb-rows-31-53.png)

**第 31–53 行。** 第 45–48 行的描述与后门路径编号有差异，最后几行给出清除及屏蔽寄存器的访问类型。

</details>
