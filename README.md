# RL78/G23 IICA0 实战：怎样不释放总线，完成 EEPROM 随机读？

[English documentation](README.en.md)

发送 10 个字节，再读出 10 个字节，看起来只是入门实验。真正值得拆开看的却是读操作的前半段：主机已经发出了写方向的地址，为什么下一步还可以不发送 STOP，直接切换成读方向？如果从机没有回答，为什么软件会一直停在等待函数里？

这个工程保留了 Smart Configurator 生成的 IICA0 驱动，又在同一个项目中加入了一套自定义的中断状态机。应用通过 `R_IICA0_wait_comend(0)` 保持总线，再次请求 START，实现 EEPROM 的 **16 位字地址 + repeated START 随机读**。它不需要额外的软件模拟 I²C，也没有把整个读写过程塞进 ISR。

> 本文根据仓库中的实际源代码、配置和历史 MAP 文件整理；所有新图均为解释用原理图，不是实测波形。仓库没有可直接查明 EEPROM 确切型号、板卡接线和完整总线采集的记录。以下是可复现实验设计，而不是新的硬件验证报告。

![IICA0, EEPROM and logic analyzer connections](docs/iica0-wiring.svg)

## 1. 先把实验台搭对

目录名中有 `100GLG`，但这个字符串不是引脚数的可靠依据。实际 [.scfg](G23_100GLG_I2C.scfg#L12) 和 [.cproject](.cproject#L47) 选择的是 **R7F100GLGxFB，RL78/G23，64 引脚 LFQFP**。以原厂 [R7F100GLG2DFB 产品参数](https://www.renesas.com/en/products/rl78-g23/part-details/r7f100glg2dfb-ba0) 为该型号的一个具体例子：128 KiB Code Flash、16 KiB RAM、8 KiB Data Flash、32 MHz。工程中的 `x` 不足以进一步确定板上芯片的完整温度/封装后缀。

| 连接 | MCU 端（封装引脚） | 外部器件端 |
|---|---|---|
| SCL | P60 / SCLA0，17 脚 | EEPROM SCL |
| SDA | P61 / SDAA0，18 脚 | EEPROM SDA |
| 供电 | 按实际板卡供电及 EVDD0 I/O 电压 | EEPROM VCC，确认同一兼容的逻辑电平 |
| 地 | VSS/EVSS0 按板卡设计 | GND，共参考地 |
| 上拉 | 两根总线各一只上拉电阻至兼容电源 | 外置或模块已带，先确认总并联阻值 |
| 地址与写保护 | 不由 MCU 的 `SVA0` 决定 | 选择响应 7-bit 地址 `0x57` 的器件/硬件配置；允许写入，依具体数据手册 |

[P60/P61 的配置](G23_100GLG_I2C.scfg#L230-L235) 可对照 [RL78/G23 硬件手册 §1.4.8](https://www.renesas.com/en/document/man/rl78g23-users-manual-hardware?language=en&r=1054311#page=59)。不要直接套用其他封装的引脚序号。这里没有记录实际板卡或 EEPROM 型号；24xx 系列中地址脚和页写入大小因型号而异。

I²C 的高电平来自上拉电阻，而不是主机主动输出高电平。一个用于理解 RC 的假设例子：4.7 kΩ 和 100 pF 的单条总线，从 30% 到 70% 的上升时间约为 `0.8473 × R × C = 0.398 µs`，3.3 V 下低电平时理想上拉电流约 0.70 mA。这不是本板测量值，也不是要求所有设备必须使用 4.7 kΩ。应根据实际总线电容、器件灌电流和数据手册做选择。没有上拉、地址不匹配、地线未共地、电平不兼容，都会让代码调试失去意义。

**建议只连接专用实验 EEPROM。** 本程序上电运行后会反复改写 `0x0008` 开始的数据，不是只读工具，也不适用于存放重要参数的器件。长期循环还会消耗 EEPROM 的写入寿命。

## 2. 32 MHz 怎样变成 100 kHz？

打开 `G23_100GLG_I2C.scfg`，而不是从空白工程重新开始：

| 配置项 | 当前仓库的值 | 用处 |
|---|---|---|
| 编译器 | CC-RL v1.12.01 | [.cproject](.cproject#L16-L21) 中明确记录 |
| BSP | 1.70 | [.scfg](G23_100GLG_I2C.scfg#L303-L304) |
| IICA0 生成组件 | master mode 1.5.0 | [.scfg](G23_100GLG_I2C.scfg#L242-L301) |
| 高速片内振荡器 | HOCO 32 MHz，fCLK 32 MHz | [.scfg 时钟设置](G23_100GLG_I2C.scfg#L39-L127) |
| IICA0 计数时钟 | fCLK/2，即 16 MHz | `IICCTL01 |= _01_IICA_fCLK_HALF` |
| 总线模式 | Standard mode，100000 Hz | 不是 400 kHz Fast-mode |
| SCL 宽度寄存器 | IICWL0=0x4C（76），IICWH0=0x55（85） | 低/高相位的硬件参数 |
| IICA0 自地址 | SVA0=0x10 | 本机地址寄存器，不是目标 EEPROM 地址 |
| 中断 | INTIICA0 priority 0 | 运行时 ISR 使用寄存器组 RB3 |
| TAU0 ch1 | interval timer 1.4.0、CK0=fCLK，TDR01=0x063F | STOP 后的 50 µs 等待 |

实际寄存器初始化位于 [Config_IICA0.c](src/smc_gen/Config_IICA0/Config_IICA0.c#L59-L90)。首先打开 IICA0 的时钟、暂时关闭模块及中断，配置 P6 的两根线、速率和控制位，再使能 IICE0、释放 LREL0。生成代码还设置 `STCEN0=1`（允许模块使能后尚未检测到 STOP 时产生初始 START）、`IICRSV0=1`（禁止通信预留）、`SPIE0=0`（STOP 检测不产生中断）、`WTIM0=1`、`ACKE0=1`。读取 [Config_IICA0.h 的两个宽度常量](src/smc_gen/Config_IICA0/Config_IICA0.h#L43-L45)，你可以算出 16 MHz 时基的单拍是 62.5 ns，两个寄存器的裸计数尺度分别为 4.75 µs、5.3125 µs。这只是帮助理解数量级；寄存器的实际时序公式、内部同步、外部上升沿以及时钟拉伸都会影响测得的周期。**100 kHz 是配置目标，不是这两个数字直接相加后得到的实测频率。**

TAU01 则是另一码事：[TAU 配置](G23_100GLG_I2C.scfg#L330-L388) 使用 32 MHz 而不是 IICA 的 16 MHz。[Config_TAU0_1.c](src/smc_gen/Config_TAU0_1/Config_TAU0_1.c#L53-L75) 设为间隔定时、预装 1599，理想周期为 `(1599 + 1) / 32 MHz = 50 µs`。自定义 `wait_time()` 清 TMIF01、屏蔽 INT TM01、启动通道、轮询标志，再停止；它是前台等待，不是依靠 TAU ISR 回调。不要把它与 IICA0 的 START 等待计数器混为一谈。

## 3. 从 `0xAE` 到 `0x57`：先分清两个地址

main() 使用的 `sladr8 = 0xAE` 是带方向位的完整地址字节：

- `0xAE = 1010 1110₂`：左侧 7 位是设备地址 `0x57`，最低位 0 表示写。
- `0xAF = 1010 1111₂`：仍是设备 `0x57`，最低位 1 表示读。
- `0x0008`：EEPROM 内部存储单元地址，两个字节按高字节优先发出，与 I²C 设备地址是两回事。

所以逻辑分析仪以 7 位格式显示 Write 0x57、Read 0x57 是正确的；以原始 8 位字节展示则为 AE 和 AF。不要把 0x57 直接传给本程序的 `Master_Send`：那条 API 只会清最低位，不会再左移一位。

以下是 [main() 的实际数据准备和传输](src/G23_100GLG_I2C.c#L43-L143)，摘录简化为实验意图。源码对每个调用返回值作了检查。

```c
write_data[0] = 0x00;
write_data[1] = 0x08;
for (i = 0; i < 10; i++)
    write_data[i + 2] = 0x10 + i;
```

| EEPROM 字地址（hex） | 0008 | 0009 | 000A | 000B | 000C | 000D | 000E | 000F | 0010 | 0011 |
|---|---|---|---|---|---|---|---|---|---|---|
| 写入字节 | 10 | 11 | 12 | 13 | 14 | 15 | 16 | 17 | 18 | 19 |

10 个数据加 2 个地址字节共占 12 字节。`g_Rx_buff[16]` 足以接收 10 字节；`g_Tx_buff[16]` 虽然声明了，并没有参与这个实际应用。比较时跳过 `write_data` 前两个字节，而不是把读出的第一项与 0x00 比较。

页写入有一个隐藏条件：起始位置 0x0008、长度 10 到达 0x0011。假如外部 EEPROM 的页大小只有 16 B 且页写到页尾会回卷，那么最后两字节可能写到本页开头，并非写到 0x0010/0x0011；32 B 页则没有跨界。需要阅读**所用器件**的数据手册，在必要时拆分写入。单看设备地址无法判定页大小。

## 4. 一轮实验，为什么只有两次 STOP？

![EEPROM transaction with repeated START](docs/iica0-transaction.svg)

下面是**预期协议**，A 表示接收方 ACK，N 表示接收方 NACK，S/Sr/P 分别为 START、repeated START、STOP。每字节包含 8 位数据和第 9 个应答位。

| 阶段 | 软件调用 | 线上预计字节 | 理想 SCL 数 |
|---|---|---|---:|
| 写入 | `Master_Send(0xAE, write_data, 12)` + `wait_comend(1)` | S AE A 00 A 08 A 10 A … 19 A P | 13×9=117 |
| 内部编程 | STOP 后软件延时 5 ms | 总线空闲，未实现 ACK polling | 0 |
| 随机读：设地址 | `Master_Send(0xAE, addr_buf, 2)` + `wait_comend(0)` | S AE A 00 A 08 A | 3×9=27 |
| 随机读：取数据 | `Master_Receive(0xAE,g_Rx_buff,10)` + `wait_comend(1)` | Sr AF A 10 A … 18 A 19 N P | 11×9=99 |
| 比较与间隔 | 10 字节相等则 success=0x88，然后延时 5 ms | 进入下一轮 | 0 |

按名义 100 kHz 算，纯时钟数为 243，约 2.43 ms；加上两次 5 ms 软件延时和两次成功 STOP 路径中的名义 50 µs，数量级是 12.53 ms/轮，约 80 轮/秒。这不包含 START/STOP 开销、ISR 伸长 SCL、软件比较或其他等待；不能作为实测写入吞吐量或寿命计算依据。实际器件的写周期上限也不一定是 5 ms，固定等待不等于确认编程完成。严谨的应用应按器件规范选择 ACK polling 或有界、足够的延时。

重点在地址设置后的 `wait_comend(0)`：成功时**不发 STOP**，但前台已经获得了传输完成的结果。总线仍由 MCU 持有，下一次接收 API 走同一个 START 请求，由硬件在持有总线时发 repeated START。这不是两根线重新初始化，也不是新的软件模拟 I²C。主机最后一个接收字节发送 NACK 表示“我不需要更多数据”，与从机对设备地址或写入数据的 NACK 错误完全不同。

## 5. 同一个文件，哪一套 ISR 才是真的在跑？

这是这个工程和许多纯生成代码例程最不同的地方。

在 [Config_IICA0_user.c 第 33–34 行](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L28-L45) 定义 `USER_MODE`、`USER_MODE2`。文件上半部是生成的 ISR/回调实现，条件为 `#ifndef USER_MODE`，所以当前编译不走那条路径；下半部 `#ifdef USER_MODE` 才是真正使用的自定义实现。生成的 [Config_IICA0.c](src/smc_gen/Config_IICA0/Config_IICA0.c) 仍然提供外围初始化及 `R_Config_IICA0_Master_Send/Receive`，但 main() 调用的是另一组名字 `R_IICA0_Master_Send/Receive`。不能把两套 API 和状态变量混搭。

| 特征 | 生成 API（保留作参考） | main() 使用的 API |
|---|---|---|
| 发送 | `R_Config_IICA0_Master_Send(adr,buf,len,wait)` | `R_IICA0_Master_Send(sladr8,buf,len)` |
| 中断状态 | `g_iica0_master_status_flag` 等 | `g_status`、`g_tx_cnt`、`g_rx_cnt` |
| 完成后 | 非当前编译分支的生成回调请求 STOP | 自定义 ISR 置 TX_END/RX_END，前台决定是否 STOP |
| START 等待 | 8 位 wait 参数递减检查 STD0 | `WAITTIME=1000` 循环检查 + MSTS0 |
| 操作形式 | 生成代码接口 | 同时提供启动、轮询、等待、保持总线等接口 |

不要因为 `.scfg` 开启了 TX/RX/error callback 就认定这些生成回调在本工程执行。当前 ISR [绑定 INTIICA0、bank=RB3](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L267-L345)，首先检查 `IICS0 & 0x80`（主机状态），再调用自定义 handler，slave 分支不做任何事。

![IICA0 control-flow and states](docs/iica0-states.svg)

### 5.1 START 已经请求，为什么还要检查 STD0？

[R_IICA0_bus_check()](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L1037-L1070) 首先确保软件没有 `0x10` 忙标志，然后检查硬件 `MSTS0==1 || IICBSY0==0`：自己正在持有总线，或总线空闲，都有资格请求 START。

[R_IICA0_StartCondition()](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L950-L989) 才去写 `STT0=1`，循环读取 `STD0`，最终要求 `MSTS0=1 && STD0=1`。STT0 是触发请求，STD0 是硬件检测 START 的状态位，不是某个软件回调“置 1”的变量。已经设置 STT0 不代表总线上确实出现了 START。逻辑分析仪上应该看到 SCL 高时 SDA 下降；看不到，先检查连线、模块使能、总线忙、时钟及被其他器件拉住的线。

`WAITTIME=1000` ([定义](src/smc_gen/Config_IICA0/Config_IICA0.h#L66-L86)) 是循环次数，不是 1000 µs。即使 CPU 为 32 MHz，也无法仅用 `1000/32 MHz` 得到确定超时，因为分支、SFR 读取、编译选项、指令周期和中断都参与耗时。需要用 disassembly 或独立计时测量来标定。START 失败时返回 0x8F，尚未进入设备地址/数据应答阶段。

### 5.2 一个写字节如何接上另一个写字节？

实际写入口 [R_IICA0_Master_Send()](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L619-L642) 把 `g_adr_flag=0`，设置缓冲区地址和剩余计数，令 `g_status=TX_SADDR(0x18)`，最后向 IICA0 寄存器写入去掉最低位的地址值。此时返回 SUCCESS 只是成功**启动**传输。

地址传完后，ISR 通过 `STD0`、`ACKD0`、`TRC0` 判断当前阶段。在 [handler 的地址应答和发送路径](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L353-L545)，从机 ACK 则进入 TX_MODE；写一字节到 IICA0、指针加一、剩余数量减一。这里的 `g_tx_cnt` 归零代表最后一字节已交给外围，并不是最后一个 ACK 已到。下一次字节完成中断确认最后的应答后才置 `TX_END(0x22)`。

若地址未应答，则置 `NO_SLAVE(0x80)` 并请求 STOP；若写入数据未应答，则置 `NO_ACK(0xC0)`，等待前台观察错误并处理 STOP。这两个状态能把“找不到器件”与“器件拒收数据”分开。

### 5.3 为什么接收最后一个字节需要改 WTIM0？

进入读方向的 [地址 ACK 路径](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L425-L440) 后，控制器设置 `WTIM0=0`（8-bit wait）和 `ACKE0=1`，写入 `DUMMY_DATA=0xFF` 以释放等待、启动接收。0xFF 在这里是操作寄存器的 dummy 值，不是额外的 EEPROM 用户数据字节。

[接收路径](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L559-L595) 每收到一个字节，从 IICA0 取数据到缓冲区并递增 `g_rx_cnt`。只要还没收满，就通过 `WREL0=1` 继续。第 10 个数据取出后，设置 `ACKE0=0, WTIM0=1, WREL0=1`，让最后一字节的应答成为 NACK，并回到 9-clock wait。随后完成应答的 ISR 才给出 `RX_END(0x24)`。这是为什么读取计数到 10 和实际读事务完成不是同一个硬件时刻。

### 5.4 前台与中断怎样交接？

状态位由自定义 ISR 更新，前台通过 [R_IICA0_poll()](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L727-L749) 观察。它不是直接等待某个 GPIO：

| g_status | 含义 | poll() 的返回 |
|---|---|---|
| 00、12、14、16、18 | 总线空闲/传输进行状态 | ON_COMMU (01) |
| 20 / 22 / 24 | 持有总线 / 发送完成 / 接收完成 | SUCCESS (00) |
| 80 / C0 / 8F / FF | 地址 NACK / 数据 NACK / 总线错误 / 参数错误 | 原值（若作为状态进入 poll） |

注意 `BUS_FREE=0` 不代表 poll() 返回 SUCCESS；函数把小于 0x20 的正常状态归为 ON_COMMU。参数错误 0xFF 在 RX 参数检查时可以直接返回，未必写入 g_status。通常应仅在已经成功发起传输后调用 wait_comend()。它不断调用 poll()，直到成功或错误；成功且参数为 0 时保留总线，否则调用 STOP 和 50 µs 等待。这就是前台不必处理每个字节、却仍可控制事务边界的原因。

另有 [R_IICA0_Tx/Rx](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L802-L918)，使用 7 位设备地址自行左移，支持一个 8 位寄存器地址；不是 main() 的 16 位 EEPROM 字地址接口，也不是简单换个函数名即可替换。它们以 50 µs 间隔轮询，成功后保留总线，仍需调用者管理结束。

## 6. 如何用这个工程定位“卡死”，而不是只看 success？

先读代码，再做实验。在 [自定义驱动](src/smc_gen/Config_IICA0/Config_IICA0_user.c) 中可以直接确认几处值得留意的边界：

| 现象 | 源码上可见的原因或风险 | 建议确认 |
|---|---|---|
| START 后立刻返回 BUS_ERROR | [StartCondition()](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L950-L989) 的有限循环未得到 MSTS0 + STD0 | 同时检查 SCL/SDA 波形、IICE0、IICBSY0、STD0、MSTS0。先有 START 再谈地址 ACK。 |
| 前台一直在 wait_comend() | [wait_comend()](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L765-L784) 没有总体超时，若 INTIICA0 未推进 g_status 就无退出条件 | 检查 EI()、IICAMK0、IICAIF0、g_status、收发计数及是否被调试器暂停；用独立定时器约束整体事务。 |
| STOP 请求后偶发异常 | [StopCondition()](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L1008-L1024) 的 `if (1 == SPD0);` 有多余分号，下面无条件置 BUS_FREE 并 break。函数之后仍检查 SPD0，但 wait_comend() 忽略其返回值。 | 比较 STOP 波形和 SPD0、检查实测电气和调用返回；将修正条件及错误传播作为后续单独验证项。 |
| 错误后后续循环一直失败 | main() 调用 [R_Config_IICA0_Stop()](src/smc_gen/Config_IICA0/Config_IICA0.c#L98-L101)，它仅将 IICE0=0。后续循环没调用 Create 或另一个重新启用路径。 | 记录 IICE0 与软件状态，按照手册设计有界恢复顺序；Stop 不等于重新初始化。 |
| success=0x88，但当前读回失败 | success 只在首次比较成功时置 0x88，之后失败或比较不等并未清零。 | 将本轮结果与累计成功分开记录，不把粘滞标志当作当前状态。 |
| 调试或其它模块使用了 TAU01 | [wait_time()](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L926-L939) 等待 TMIF01 也没有限时；假如时钟关闭或资源冲突，50 µs 并非必然。 | 查 TAU0EN、TMR01、TDR01、TMIF01；保证该通道只被明确的使用者控制。 |

还有一个接口细节：[头文件声明 `R_IICA0_check_`](src/smc_gen/Config_IICA0/Config_IICA0.h#L142) 与 [实现 `R_IICA0_check_comstate`](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L707-L712) 名字不一致。main() 没调用这两个接口，使用者若新增调用，应先核对声明及实现。

这些都是可以静态定位的现有代码问题或风险，并不是已经通过硬件复现的故障。本文没有修正固件，也没有证明某一风险就是特定板卡问题的根因。

## 7. 把工程导入 e² studio：先做一轮可观察实验

1. 使用 e² studio 导入现有工程根目录的 Eclipse 项目（[.project](.project)、[.cproject](.cproject)），推荐先安装已记录的 CC-RL 1.12.01，选择 HardwareDebug。仓库历史文件路径中有 `e2workspace_202307`，只能作为历史工作区名称线索，不等于发布了精确 IDE build 号。
2. 打开 Smart Configurator 对照上面的配置。生成前先备份或提交，尤其比较 Config_IICA0_user.c/.h 的自定义部分、`USER_MODE` 和 `bank=RB3`。不要直接用新组件覆盖状态机，再拿旧 MAP 对比。
3. Clean/Build，确认没有编译、链接错误并检查新生成的 MAP。仓库 [旧 MAP](HardwareDebug/G23_100GLG_I2C.map#L45-L85) 时间为 2025-10-02，Renesas Optimizing Linker V3.05.00；其中 .text 0xA0=160 B、.textf 0x7CD=1997 B、.RLIB 0x2F7=759 B、.bss 0x49=73 B。这些只是历史分段占用，不是 MCU 的容量上限，也不是重新构建测出的数值。历史 MAP 列出 IICA0、TAU01、BSP 和 main 对象文件。
4. 使用隔离的低压实验板和可改写的 EEPROM，确认供电后连接 SCL/SDA/地。旧 [HardwareDebug.launch](G23_100GLG_I2C%20HardwareDebug.launch) 为 RL78 serial、COM12、停在 main，设置里允许 Flash 编程且启用擦除；这不是已验证的 E2 Lite 配置，按自己的调试器/串口重新设置。先检查选择的目标和调试器是否允许安全烧写，不直接照搬历史下载设置。
5. 在 e² studio Watch 中添加 `g_status`、`g_tx_cnt`、`g_rx_cnt`、`write_data`、`g_Rx_buff`、`success`。逻辑分析仪以 SCL/SDA 采样，约 1–10 MS/s 作为观察 100 kHz 总线数字信号的起点，模拟上升沿另用示波器看。连续运行一轮再停，断点不要设在每次 IICA ISR 内改变等待行为。
6. 看总线上是否出现 AE-00-08-10...19-P，然后 AE-00-08-Sr-AF-10...19-N-P；分别记录 ACK、Sr、STOP 与高低电平实际时间。成功时 RX 为 10 至 19，success=0x88。收不到地址 ACK 就先修电气、设备地址或写周期，不直接判 EEPROM 数据错。
7. 不为了制造故障去短接供电或带电插拔。若需要验证 NACK 路径，可在已知安全配置的实验板上使用不存在的设备地址进行受控测试，并记录返回、STOP、IICE0、恢复后是否能开始下一轮。这个测试步骤是建议，不是本仓库已有结果。

## 8. 源码索引和现有证据

| 入口 | 为什么值得打开 |
|---|---|
| [src/G23_100GLG_I2C.c](src/G23_100GLG_I2C.c) | 12 byte 写、16 bit 指针、repeated START、10 byte 读回比较 |
| [Config_IICA0.c](src/smc_gen/Config_IICA0/Config_IICA0.c) / [.h](src/smc_gen/Config_IICA0/Config_IICA0.h) | 寄存器时序配置、两套 API 和状态常量 |
| [Config_IICA0_user.c](src/smc_gen/Config_IICA0/Config_IICA0_user.c#L241-L1076) | 当前有效的 ISR、指针/计数器和 START/STOP 状态机 |
| [Config_TAU0_1.c](src/smc_gen/Config_TAU0_1/Config_TAU0_1.c) | 50 µs 通道配置 |
| [r_cg_systeminit.c](src/smc_gen/general/r_cg_systeminit.c#L54-L63) | 先复位外设，然后初始化 TAU0 和 IICA0 |
| [G23_100GLG_I2C.scfg](G23_100GLG_I2C.scfg) / [.cproject](.cproject) | 版本、时钟、引脚、编译选项 |
| [HardwareDebug MAP](HardwareDebug/G23_100GLG_I2C.map) | 原工程留下的链接证据 |
| [2025-10-01_13-09-28.kvdat](2025-10-01_13-09-28.kvdat) | 已存在的非 UTF-8 文件，当前未解析其数据；不能据此声称拿到了总线实测波形 |

阅读依据：厂商 [RL78/G23 硬件手册](https://www.renesas.com/en/document/man/rl78g23-users-manual-hardware) 中的 IICA 和 TAU 章节，以及源码的寄存器设置。协议时序概念可补充对照 [RL78/G13 IICA Master Transmission/Reception Rev.2.01](https://www.renesas.com/en/document/apn/rl78g13-serial-interface-iica-master-transmissionreception-cc-rl-rev201)，后者是同系列参考，不替代 G23 的硬件手册。BSP 的原厂英文说明亦随工程保留于 [r01an5522ej0170-rl78-bsp.pdf](src/smc_gen/r_bsp/doc/en/r01an5522ej0170-rl78-bsp.pdf)。

原有生成文件、版权声明、可执行文件和历史快照均保持不变。本文仅新增说明和原理图：静态源码与配置已核对，未重新编译、烧录或上板运行。
