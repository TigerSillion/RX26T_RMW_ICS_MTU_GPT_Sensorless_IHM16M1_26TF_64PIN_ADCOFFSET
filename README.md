# RX26T 64 引脚无感 FOC：从 0x78C 这个 ADC 零点开始

[English version](README.en.md)

把电机停住，功率级不输出有效转矩，电流 ADC 应该是多少？很容易回答「12 位 ADC 的中间值 2048」。但对一块自制 64-pin RX26T 控制板，答案未必是 2048：工程里的注释记录 AN000/AN002 在零电流时为 **0x781（1921）**，真正参与运算的常数却是 **0x78C（1932）**。

这里的目标不是重新写一套电机算法，而是沿着已有 Renesas 无感矢量控制工程，解释更换控制板、逆变板及模拟前端之后，**ADC 计数怎样变成电流反馈，零点又怎样影响控制和保护**。更有意思的是，工程并非只减一次固定零点：驱动层先计算电流，启动时还有一次运行时偏置计算。

> 仓库原说明「自制64PIN 26TF开发板，调整 ADC 零点」。以下以 main 初始源码 `5fc36dd456c271accb5b5216b68d3a3b9687269d` 为技术基线，图为根据寄存器和代码整理的原创示意，数值为参数计算或合成示例。仓库未包含完整原理图、示波器原始波形、零点连续采样文件或电机实测曲线；注释中的 0x781 是已有记录，不代表这次文档整理重新测得。未进行新编译、下载或上电试车。

## 先确认：它到底是哪套工程？

| 项目 | 当前 main 的实际配置 |
| --- | --- |
| MCU | RX26T，项目器件 R5F526TFCxFM，64-pin LQFP（0.50 mm）；512 KB Code Flash / 64 KB RAM / 16 KB Data Flash；Single Bank |
| 编译与 IDE | e² studio CC-RX v3.05.00，C99 / UTF-8，TFU 选项 v2；无 RTOS，HardwareDebug |
| 调试器 | 保存的 launch 配置为 E2 Lite (RX)，目标 R5F526TF；原配置含调试器供电设置，接线前检查实际供电策略 |
| 时钟 | HOCO 16 MHz → PLL ×15 = 240 MHz → ICLK/PCLKA/PCLKC 120 MHz；PCLKB/PCLKD/FCLK 60 MHz |
| 功率级参数 | IHM16M1 配置分支；24 V nominal Vdc，0.33 Ω 分流，增益 1.53，电压比例 16 |
| PWM | MTU3、MTU4 互补 PWM 模式 2，20 kHz，2 µs 死区，六路有效输出。**标题有 GPT，但当前实际 PWM 路径是 MTU 而非 GPT** |
| ADC | S12AD0 AN000/AN002/AN003，双分流相电流 + 母线；S12AD2 AN200 同触发但未参与当前控制取值 |
| 控制 | 无感 BLDC/PMSM 速度环；双分流、SVPWM、反电动势估计、PLL；默认弱磁关闭，开环减振及无感切换开启 |
| 在线调试 | Renesas Motor Workbench/ICS2，SCI6 PB2/TXD6、PB1/RXD6，优先级 6 |

配置来源：[`.cproject`](.cproject#L15-L44)（器件/CC-RX），[TFU/C99](.cproject#L84-L87)，[双/单 Bank 选项](.cproject#L240-L242)，[Smart Configurator 工程](RX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1.scfg#L1-L20)，[BSP 型号、封装与容量](src/smc_gen/r_config/r_bsp_config.h#L65-L94)，[时钟配置](src/smc_gen/r_config/r_bsp_config.h#L226-L347)。生成文件表头中 MTU3/4 组件 1.11.0，S12AD0/2 2.5.0，CMT0 2.3.0，POE 1.11.0；配套 [BSP 用户手册（Rev.7.41）](src/smc_gen/r_bsp/doc/en/r01an1685ej0741-rx-bsp.pdf)、[BSP README](src/smc_gen/r_bsp/readme.txt) 保留。工具链安装版本、板的实际器件完整后缀和实际电源不能仅由工程目录名反推。

## 给自制控制板接信号之前，看端口而不是猜针号

![64 引脚控制板功能分配（源码示意，非接线原理图）](docs/images/pin-map-zh.svg)

源码 [MTU pin 初始化](src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4.c#L101-L123)、[ADC0 pin 初始化](src/smc_gen/Config_S12AD0/Config_S12AD0.c#L85-L99)、[通用 pin 生成文件](src/smc_gen/r_pincfg/Pin.c#L43-L89) 与 [驱动读值/写比较寄存器](motor_module/Config_MOTOR/Config_MOTOR.c#L287-L344) 共同确定了下面的信号用途。这里使用 MCU 端口名，不捏造控制板排针号。

| 功能 | 端口/外围 | 数据路径 |
| --- | --- | --- |
| U 相电流 | P40 / AN000 | S12AD.ADDR0 → u2_iu_ad |
| W 相电流 | P42 / AN002 | S12AD.ADDR2 → u2_iw_ad |
| 母线电压 | P43 / AN003 | S12AD.ADDR3 → u2_vdc_ad |
| V 相电流 | 无独立测量 | V = −(U + W)，无效原始 ADC 字段用 0xFFFF |
| 额外 ADC | P52 / AN200 | S12AD2.ADDR0；板载 VR 读函数调用已注释 |
| 第一组 MTU 输出 | P71 MTIOC3B / P74 MTIOC3D | 主比较 MTU3.TGRB，写 buffer TGRD（W duty） |
| 第二组 MTU 输出 | P72 MTIOC4A / P75 MTIOC4C | 主比较 MTU4.TGRA，写 buffer TGRC（V duty） |
| 第三组 MTU 输出 | P73 MTIOC4B / P76 MTIOC4D | 主比较 MTU4.TGRB，写 buffer TGRD（U duty） |
| ICS 通信 | PB2 TXD6 / PB1 RXD6 | [0x61 通道配置](app/cfg/r_app_control_cfg.h#L48-L60)，[RX26T ISR 选择](app/rmw/r_app_rmw.h#L208-L228) |
| LED | P21 LED1、P20 LED2 | [GPIO 输出和 LED 操作](src/smc_gen/Config_PORT/Config_PORT.c#L43-L106) |

注意：三组 MTU 端口对应代码中哪一相，可以从 buffer 写入次序看到，但还没有实际 gate driver 上下管输入、线上反相关系、功率板排针及硬件走线。不能据此直接接高低桥。MTU TOCR2 设定初始低/active high，仍要确认实际驱动器逻辑。

[逆变器参数文件](motor_module/cfg/r_motor_inverter_cfg.h#L37-L76) 选中 IHM16M1（不是同文件里的 MCILV1 参数），软件 ADC 参考值 3.3 V；而生成的 [BSP MCU VCC 参数](src/smc_gen/r_config/r_bsp_config.h#L558-L565) 和 .scfg 声明 5 V。**两者是不同物理量**，不能直接判定板的参考电压。对实际供电、AVCC/AVSS、VREF 路径、分流放大器参考和增益做独立测量，才能确认 ADC 换算系数；也必须确认模拟输入绝不超出该芯片相应引脚的电气限制。仅修改软件 Vref 并不会改变硬件参考电压。

## 把十六进制计数和实际电流接起来

驱动初始化 [R_MOTOR_DRIVER_ParameterUpdate](motor_module/driver_rx/r_motor_driver.c#L87-L105) 算的是每个 ADC digit 对应的电流和母线电压：

```text
ADC 输入电压/count = 3.3 / 4095 = 0.805861 mV/count
I/count = 3.3 / (4095 × 0.33 × 1.53) = 1.596080 mA/count
Vdc/count = 3.3 / 4095 × 16 = 12.893773 mV/count

Iu_raw = (1932 − ADDR0) × I/count
Iw_raw = (1932 − ADDR2) × I/count
Vdc    = ADDR3 × Vdc/count
```

其中 4095 来自 [Config_MOTOR.h](motor_module/Config_MOTOR/Config_MOTOR.h#L246-L251)，0x78C 和注释里的 0x781 来自 [r_motor_module_cfg.h](motor_module/cfg/r_motor_module_cfg.h#L51-L65)，不是通用 12 位 ADC 必须这么定义。驱动的减法方向是 **零点 − ADC 原始值**（电流极性由软件这样定义，不能用另一个板的同名采样通道直接套用）。见 [实际换算](motor_module/driver_rx/r_motor_driver.c#L117-L128)。

![不同固定零点对计数—电流曲线的影响（计算值）](docs/images/adc-offset-zh.svg)

以注释中 0x781 的零电流计数为条件：

| 固定零点 | 十进制 | 对 1921 输入的计算结果（偏置扣除前） |
| --- | ---: | ---: |
| 常见假设 0x800 | 2048 | +202.702 mA |
| 工程 0x78C | 1932 | +17.557 mA |
| 假设直接取注释值 0x781 | 1921 | 0 mA |

常数差 11 count，相当于 ADC 引脚约 8.865 mV，经过增益 / 分流换算为 17.56 mA，并不代表电机真实流过这么多电流。根据设定，1921 count 约 1.548 V；1932 count 约 1.557 V。注意这里是根据配置计算的电压，未用万用表测量。

再做一个合成算例，假设 ADDR0=1860，ADDR2=1980，ADDR3=1861：

| 量 | 计算结果（尚未扣除运行时偏置） |
| --- | ---: |
| U=(1932−1860)×1.59608 mA | +0.114918 A |
| W=(1932−1980)×1.59608 mA | −0.076612 A |
| V=−(U+W) | −0.038306 A |
| Vdc=1861×0.01289377 | 约 23.995 V |

若 U/W 同时有相同方向的固定误差，V 的重构误差是两者负和。三相算出来总和为零只是重构公式成立，**不能证明采样零点正确**。真正看误差，要同时保存两路原始 count、换算及扣除偏置前后的值。

## 为什么固定零点后仍然做一次启动校准？

这是最值得读的一段源码：[CurrentInterrupt](motor_module/sensorless_vector_rx/r_motor_sensorless_vector_api.c#L363-L475) 与 [OffsetCalibration](motor_module/current_rx/r_motor_current_api.c#L452-L487)。

1. 启动代码先令运行态回到 INIT，写入相同 50% 三相占空请求，再开启 PWM 输出（[状态机动作](motor_module/sensorless_vector_rx/r_motor_sensorless_vector_action.c#L46-L58)）。
2. 每次 ADC0 扫描结束中断，先读 U/W/Vdc，将 U/W 转换为电流，减去运行偏置，再计算 V；随后执行软件过流/过压/欠压/超速检查。
3. 若已在 RUN 且校准标志未置位，将三相比较占空设为同一个 neutral duty，调用偏置校准函数；校准标志为 1 后才进入正常 CurrentCyclic、更新 U/V/W duty。
4. 速度环在 INIT 时等待偏置完成才进入 BOOT，之后根据参考状态转 DRIVE（[速度环](motor_module/sensorless_vector_rx/r_motor_sensorless_vector_api.c#L285-L355)）。

**为何两个零点不矛盾？** 固定 macro 让驱动有一个初始物理合理值；偏置平均再按本次启动修正每路误差。两者一层以 count 为单位、一层以 A 为单位。不能把运行平均得到的 A 值直接填入十六进制 macro。

但读源码还能看见一个计数细节：偏置计数先加一，在达到 `u2_offset_calc_time` 时直接置标志、用 sum/目标次数计算；否则才把当前样本加入 sum。初始计数和 sum 均为零（[初始化](motor_module/current_rx/r_motor_current_api.c#L55-L68)）。因此默认 512 的情况下，**调用 512 次，只累加前 511 次，然后除以 512**。在每次输入完全相同、没有中断丢失且按默认值运行的理想模型，剩余偏差为原偏差的 1/512。用前面 +17.55688 mA 的条件计算，偏置 ≈17.52259 mA，剩余约 34.29 µA（不宣称该值能被实际 ADC 分辨）。若目标次数为 1，第一次就完成但并没有累加样本；这是边界行为，不能把任意 GUI 参数视为有效校准。

这只证明现有算法的计数语义，并不是现场故障或生产修复。中性 duty 也不保证实际零电流；续流、电机运动、外部偏置、噪声和转换采样时刻都可能混入平均。尤其软件保护在偏置校准之前执行，还没有消除偏置的电流也会被用于阈值判断。不能以校准为由屏蔽保护。

## 用数字看懂一拍控制，别从项目名推断

![从 MTU 触发到 ADC 结束中断、FOC 以及偏置校准（时序逻辑示意）](docs/images/control-timing-zh.svg)

真正的初始化来自 [R_CGC_Create 与外围 Create](src/smc_gen/general/r_cg_hardware_setup.c#L67-L98)：生成的 S12AD2、CMT0、IWDT、POE、MTU3/4、S12AD0 等。另一个 `motor_module/Config_MOTOR/Config_MOTOR.c` 的 Create 中旧 MTU/ADC 初始化代码被 `#if 0` 保护，实际两分流 wrapper 负责停/开输出、写 duty、启动 ADC；其 StartTimerCount 调用生成的 MTU Start。不要同时维护两个初始化副本。

| 参数 | 当前寄存器/宏 | 计算 |
| --- | --- | --- |
| MTU 时钟 | 120 MHz、分频 1 | 8.333 ns/count |
| 半载波 | MTU.TCDRA/TCBRA=0x0BB8=3000 | 理想往返周期 2×3000/120 MHz=50 µs，即 20 kHz |
| 死区 | TDDRA=0x00F0=240 | 240/120 MHz=2 µs |
| MTU3 初始计数和模式 | TCNT=240，MTU3.TMDR1 含 CMT2、BFA/BFB buffer | 互补模式 2 的生成宏注释为 trough transfer（谷底传送）；缓冲使能 |
| ADC 触发 | MTU4.TADCORA=2、UTAE enable、DTAE disable | 上数匹配请求；不是两个独立采样窗口 |
| ADC0 | ADSTRGR=0x0900（TRG4AN），single scan，12 bit 右对齐；S/H AN000/AN002，ADDISCR unused；采样状态 0x1B | 27 是配置状态数，不是 27 µs；ADC clock 宏 60 MHz |
| ADC0 ISR | S12ADI priority 12 | 名义 20 kHz 唤醒电流控制，而非 MTU ISR |
| CMT0 | PCLKB/8，CMCOR=0x0EA5=3749，priority 11 | (3749+1)×8/60 MHz=500 µs，2 kHz 速度环 |
| ICS watchpoint | 计数自增后比较 >5 | 每 6 次 ADC ISR 调用，名义 300 µs；不保证串口每次发完 |

参考 [模式/触发宏定义](src/smc_gen/general/r_cg_mtu3.h)、[MTU C 文件](src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4.c#L42-L99)、[MTU 具体寄存器常数](src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4.h#L29-L40)、[ADC0](src/smc_gen/Config_S12AD0/Config_S12AD0.c#L42-L84)、[ADC0 ISR](src/smc_gen/Config_S12AD0/Config_S12AD0_user.c#L57-L68)、[CMT0](src/smc_gen/Config_CMT0/Config_CMT0.c#L42-L75)、[CMCOR 值](src/smc_gen/Config_CMT0/Config_CMT0.h)、[速度环 ISR](src/smc_gen/Config_CMT0/Config_CMT0_user.c#L57-L67)、[ICS 计数](app/rmw/r_app_rmw.c#L317-L341)。

偏置计算 512 次调用 × 50 µs = 25.6 ms 名义调用时基；严格说第一次到第 512 次相隔 511 个周期，状态机转入 RUN 的相位还未知。函数里没有等 512 个毫秒，也不要直接按变量注释的 “/100 us” 换算。 `MOTOR_MCU_CFG_AD_SAMPLING_CYCLE` 定义 6+39，即 45 周期；从 60 MHz 宏可得到 0.75 µs 的软件计算采样时间，与 ADC 生成的 0x1B 状态设置不是一个直接等价口径。实际 acquisition、转换总时间、S/H 和两个通道是否满足当前测量窗口，需要手册、实际配置读回与波形一起确认。

电流控制输出到 MTU 的转换是 [BldcDutySet](motor_module/driver_rx/r_motor_driver.c#L166-L178)：

```text
compare = uint16_t(3000 × (1 − duty) + 240 × 0.5)
duty=0.5 → compare=1620=0x0654
duty=0.4 → compare=1920=0x0780
```

这是软件比较值，不直接宣称示波器端有 40% 精确高电平。死区、极性、buffer transfer 事件和输出许可均参与真实波形。启动时三路比较值相同是 nominal neutral request；没有硬件波形支持“实际三个门极都无电流”。

## 无感控制不止是 PWM：从 dq 到保护与实时调参

读 [R_MOTOR_CURRENT_CurrentCyclic](motor_module/current_rx/r_motor_current_api.c#L383-L444) 就能把控制链串起来：母线电压 → Id/Iq 参考 → UVW→dq → BEMF/角度更新 → 电流 PI → 解耦 → 电压限幅 → dq→UVW → 电压误差补偿 → 空间矢量调制。 [角度估算](motor_module/current_rx/r_motor_current.c#L332-L375) 在速度 PI 对应状态使用 PLL，其余状态用开环速度积分；因此不能把一条估计转速当编码器实测。

默认目标电机参数（[目标电机配置](motor_module/cfg/r_motor_targetmotor_cfg.h#L40-L63)）为 MOONS' R42BLD30L3，4 对极、R=1.3 Ω、Ld=Lq=1.3 mH、ψ=0.01119 Wb、J=3.666×10⁻⁶ kg·m²、额定 1.67 Arms、最大命令 2400 rpm。 [控制配置](motor_module/cfg/r_motor_module_cfg.h#L83-L174) 的电流、速度环目标自然频率分别为 300 Hz、3 Hz；BEMF observer 1000 Hz、PLL 20 Hz；阻尼比均为 1。启动 Id=0.3 A，Id 切换速度条件 600/400 rpm，开环切无感相差阈值 10°，切换时间 25 ms；速度变化率限制 1000 rpm/s。这里是默认参数，**不是已验证适合任何另接电机**。运行时 RMW 可替换参数，不能把工程默认值当作实测。

软件相电流保护以 `min(1.67 × √2 × 1.5, 2.5)=2.5 A` 作为初始化阈值（[阈值计算](motor_module/sensorless_vector_rx/r_motor_sensorless_vector_manager.c#L458-L472)）；Vdc >45 V、<7 V、速度超过 4500 rpm 也触发错误路径（[保护判断](motor_module/sensorless_vector_rx/r_motor_sensorless_vector_protection.c#L73-L180)）。与 2400 rpm 最大命令、2.5 A 逆变器参数不同，60 V/21.4 A 是未选中的 MCILV1 分支参数。POE3 另设置六路 MTU 输出检测、OEI1 group BL1 回调；[POE 配置](src/smc_gen/Config_POE/Config_POE.c#L42-L81) 的外部 POE8/9/10/12 等输入禁用，不能宣称板上外部比较器已经接好或有独立快速过流保护。[POE 回调](src/smc_gen/Config_POE/Config_POE_user.c#L50-L61) 先进入错误处理，随后 Stop/Start POE；[错误动作](motor_module/sensorless_vector_rx/r_motor_sensorless_vector_action.c#L108-L119) 调用 PWMControlStop。软件停止关闭 TOERA、PMR 回 GPIO low（[实际代码](motor_module/Config_MOTOR/Config_MOTOR.c#L245-L273)），不意味着任意功率板实际 gate 输出都已安全关断；相关硬件动作仍需验证。

默认 UI 是 RMW，主循环拷贝 com 参数，按写握手更新缓冲、ADC 中断中的 RMW handler 再应用参数/命令（[main](app/main/r_app_main.c#L63-L172)、[RMW 握手](app/rmw/r_app_rmw.c#L230-L308)、[中断处理](app/rmw/r_app_rmw.c#L317-L341)）。ICS2 初始化优先级 6、BRR=251、mode=1（[头文件](app/rmw/r_app_rmw.h#L65-L72)）；实际串口 BRR 解释依赖闭源库模式和时钟，不把 251 直接换成波特率。保存的 [变量表](app/rmw/var.csv) 暴露 `com_u2_offset_calc_time`、`g_st_cc`、`g_st_driver`、`g_st_sensorless_vector`、`com_f4_ref_speed_rpm` 等，注意旧地址只适用于对应构建；使用当前 MAP 重新导入 Analyzer。板载 UI 的 VR/SW1/SW2 读取已注释、局部变量未初始化或缺少返回（[板载操作](app/board_ui/r_app_board_ui_ctrl_rx26t_mcilv1.c#L35-L76)，[GPIO](src/smc_gen/Config_PORT/Config_PORT.c#L55-L70)）；不能切换到 Board UI 后就期待旋钮/按键可用。

## 复现时先做低风险观测，再讨论算法

**此处是建议的复现顺序，不是已完成的实验。** 在任何带电功率级试验之前，先确认台架隔离、接地、辅助电源、独立硬件保护与电机固定；遵守器件电气规格，避免通过调试器断点暂停一个仍有驱动的电机。

1. e² studio 导入已有 .project/.cproject，先确认 CC-RX、器件、SC 生成组件及链接库版本。保存当前源与旧生成件，避免重新生成覆盖 custom user section。HardwareDebug 目录包含旧构建路径；旧 [src/smc_gen/Config_MOTOR/subdir.mk](HardwareDebug/src/smc_gen/Config_MOTOR/subdir.mk) 引用当前树不存在的源目录，真正 wrapper 位于 [motor_module/Config_MOTOR](motor_module/Config_MOTOR)。先清理生成依赖、重新 Build，不要手改旧 .obj/.mot。
2. 在逆变输出物理禁止且无电机相电流的可控条件下，观察 ADDR0/ADDR2、实际零电流参考、电路增益及 ADC 参考；不要为了避过欠压错误而关闭保护。软件偏置计算处于 RUN 状态，静态 ADC 观测和正常 RUN 校准不是同一次条件。按板级安全要求分别验证。
3. 用两个通道的多个独立采样点测均值/偏差，而非仅凭一帧 0x781 改宏；区分 `g_st_driver.f4_ad_crnt_per_digit`、固定 count 零点与 `g_st_cc.f4_offset_iu`/ `f4_offset_iw`。测 DC 母线值与 ADDR3 对比，确认比例 16 与 3.3 V 软件量纲。
4. 对照中断标记与 ADC 结果、`u2_crnt_offset_cnt`、`u1_flag_offset_calc`，校验采样次数、偏置完成时间和过流判断输入。先确认软件观察点的采样率，不能用 ICS 每六次调用的显示数据代替完整 20 kHz 轨迹。
5. 独立低风险验证六路 PWM、实际极性、硬件禁止和 fault 行为，再进入受控电机调试；保存电流、实际/估计速度、Vdc、PWM、错误标志等同步原始数据，才能将此文的计算与实际波形做闭环比对。

## 主分支里的证据、历史产物和待合并功能

- [HardwareDebug MAP](HardwareDebug/RX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1.map#L1-L180) 是 2026-01-18 生成的 CC-RX 3.05.00 Linker 记录：RAMDATA 0x263B=9787 B、ROMDATA 0x8A1=2209 B、PROGRAM 0x55F7=22007 B（区段总大小，不等于芯片整体 Flash/RAM 余量），包含绝对工作区路径和旧库。[`.mot`](HardwareDebug/RX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1.mot) 同为仓库保留产物；没有重建来证明当前源码和二进制一致，也未硬件烧录验证。
- [RMW 目录](app/rmw) 包含 .rmt、.map、var.csv 与 ICS2 二进制库；这些是工作空间/符号/调试配置，不当作 ADC 原始波形。软件配置中闭源依赖还包括 BEMF observer、voltage error comp、flux weakening、open-loop damping、open-loop to sensorless 共 6 个库（含 ICS2）。实际可读源码/接口分布于 [current_rx](motor_module/current_rx)、[speed_rx](motor_module/speed_rx)，[历史链接参数](HardwareDebug/LinkerRX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1.tmp) 记录了这些依赖。
- [PR #1](https://github.com/TigerSillion/RX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1_26TF_64PIN_ADCOFFSET/pull/1) Windows WPF/.NET 8 GUI 脚手架、[PR #2](https://github.com/TigerSillion/RX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1_26TF_64PIN_ADCOFFSET/pull/2) 模块化调试协议、[PR #3](https://github.com/TigerSillion/RX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1_26TF_64PIN_ADCOFFSET/pull/3) C 语言替代库，均为检查时未合并的开放 PR。当前 main 树并没有这些新增模块；不能把 PR 描述中的功能写成已经可运行。原 PR 测试说明也未建立目标机完整构建或实板结果。

项目源文件保留 Renesas 版权、SPDX 及原始声明（如 [生成 MTU 文件](src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4.c#L1-L12) 与 [驱动层](motor_module/driver_rx/r_motor_driver.c#L1-L28)）；已有二进制库的许可和可分发范围应以其原始许可为准。新增 README 与示意图不改动工程、固件和已有技术资料，不重新许诺上游许可。本次为源码阅读与离线计算教学，实际板上零点、电机运行时间、波形与最终验证仍需原始实测。
