# INT_CTRL 中断控制寄存器

**来源**　`Dubhe/doc/spec/int_ctrl/int_ctrl_regfile.xlsx`，唯一工作表 `Sheet1`，共 27 行、8 列，无嵌入图片。以下按寄存器表整理，尚未核对 RTL。

## 1. 中断源和位序

`int_ctrl` 为 PU、NL、RV、VE、TE、SM 六个中断源各提供一位清除控制、一位屏蔽配置和一位状态。三个 32 位寄存器的位序一致，低 6 位有效，位 31–6 保留。表中所有位的复位值均为 0。

| 位 | 中断源 | 单位置位值 | INT_CLR 字段 | INT_MASK 字段 | INT_FLAG 对应信号 |
| ---: | --- | --- | --- | --- | --- |
| 0 | PU | `0x01` | pu_int_clr | pu_int_mask | int_reg[0] |
| 1 | NL | `0x02` | nl_int_clr | nl_int_mask | int_reg[1] |
| 2 | RV | `0x04` | rv_int_clr | rv_int_mask | int_reg[2] |
| 3 | VE | `0x08` | ve_int_clr | ve_int_mask | int_reg[3] |
| 4 | TE | `0x10` | te_int_clr | te_int_mask | int_reg[4] |
| 5 | SM | `0x20` | sm_int_clr | sm_int_mask | int_reg[5] |

## 2. 寄存器和验证路径

| 字节偏移 | 寄存器 | 类型 | 用途 | 表中后门路径的末级信号 |
| --- | --- | --- | --- | --- |
| `0x00` | INT_CLR | WC | 分源写清中断 | `int_flag0_clr[i]` |
| `0x04` | INT_MASK | RW | 分源配置中断屏蔽 | `int_flag0_mask[i]` |
| `0x08` | INT_FLAG | RO | 读取各源中断标志 | `int_reg[i]` |

表头的 `backdoor_hier` 为占位符。字段级路径的公共前缀为 `tb_top.u_core_top.u3_tile_top.u_int_ctrl.`，其中 `i` 为上表位号。例如 TE 的中断标志对应 `tb_top.u_core_top.u3_tile_top.u_int_ctrl.int_reg[4]`。其他 Tile 的实例名需另行核对。

**字段名冲突。** 第 21–26 行的 `INT_FLAG` 字段沿用了 `pu_int_mask` 等六个屏蔽字段名。其访问类型为 RO，描述为 interrupt flag，后门信号为 `int_reg`。本文按状态位解释，保留该差异供寄存器生成和验证时核对。

## 3. 地址与行为待核对项

- 表头原文为 `base_addr = 0x0000600`、`end_addr = 0x00006fff`。按字面计算，范围为 `0x0600–0x6FFF`，共 `0x6A00` 字节。工作表仅定义三个寄存器，无法据此确定地址窗口是否正确。生成绝对地址前需核对 Tile 地址译码。
- 表中没有注明屏蔽有效电平、屏蔽时是否仍记录中断、WC 的有效写值，或同一拍置位与清除的优先级。复位值不能确定这些行为。
- 建议逐源触发并比对 `INT_FLAG` 与 `int_reg`，再同时触发两路中断，检查单路清除是否保留另一路状态。分别在两种屏蔽配置下观察状态位和对外中断，确认屏蔽作用的位置。
