# Sensorless FOC on a 64-pin RX26T: starting with the ADC zero code 0x78C

[中文版本](README.md)

What ADC count should a stationary, current-free motor return? "2048, the midpoint of a 12-bit ADC," is a tempting answer. On a custom 64-pin RX26T control board the answer need not be 2048: a comment in this project records AN000/AN002 as **0x781 (1921)** at zero current, while the constant used in the calculation is **0x78C (1932)**.

The interesting part of this project is not writing a motor algorithm from scratch. It is following an existing Renesas sensorless vector-control application as its controller, inverter and analog front end change, and understanding **how ADC counts become current feedback, and how the zero point affects control and protection**. The software actually has two offset stages: the driver interprets the raw ADC code, and a startup routine calculates a second, runtime offset.

> The original repository description says "custom 64-pin 26TF development board, adjusting ADC zero". This tutorial uses the initial main source `5fc36dd456c271accb5b5216b68d3a3b9687269d` as the technical baseline. Diagrams are original drawings from register settings and source; numeric examples are derived or synthetic. The repository lacks a complete schematic, original oscilloscope traces, continuous offset samples and motor test curves. The recorded comment is evidence of what the author noted, not a new measurement. No fresh build, download or powered motor test was performed for this documentation.

## Identify what actually runs

| Item | Configuration in main |
| --- | --- |
| MCU | RX26T, project device R5F526TFCxFM, 64-pin LQFP (0.50 mm); 512 KB code flash / 64 KB RAM / 16 KB data flash; single bank |
| Compiler and IDE | e² studio CC-RX v3.05.00, C99 / UTF-8, TFU option v2; no RTOS; HardwareDebug |
| Debugger | Saved launch uses E2 Lite (RX), R5F526TF target; debugger-supply option recorded, check the real supply arrangement before connecting |
| Clock | HOCO 16 MHz → PLL ×15 = 240 MHz → ICLK/PCLKA/PCLKC 120 MHz; PCLKB/PCLKD/FCLK 60 MHz |
| Inverter parameters | IHM16M1 branch; nominal 24 Vdc, 0.33 Ω shunt, gain 1.53 and voltage gain factor 16 |
| PWM | MTU3 and MTU4 complementary PWM mode 2, 20 kHz, 2 µs dead time, six output signals. **GPT is in the project title but MTU is the actual PWM path** |
| ADC | S12AD0 AN000/AN002/AN003, two shunt phase currents and bus; S12AD2 AN200 has the same trigger but does not feed the current calculation |
| Control | Sensorless BLDC/PMSM speed loop, two-shunt sensing, SVPWM, BEMF estimation and PLL; flux weakening disabled by default; open-loop damping and sensorless switching enabled |
| Online tuning | Renesas Motor Workbench / ICS2, SCI6 PB2/TXD6 and PB1/RXD6, priority 6 |

Evidence: [project device and compiler](.cproject#L15-L44), [TFU/C99 settings](.cproject#L84-L87), [bank mode](.cproject#L240-L242), [Smart Configurator project](RX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1.scfg#L1-L20), [BSP package and memory](src/smc_gen/r_config/r_bsp_config.h#L65-L94), [clock settings](src/smc_gen/r_config/r_bsp_config.h#L226-L347). Generated headers identify MTU3/4 component 1.11.0, S12AD0/2 2.5.0, CMT0 2.3.0, POE 1.11.0; the [BSP manual (Rev.7.41)](src/smc_gen/r_bsp/doc/en/r01an1685ej0741-rx-bsp.pdf) and [original BSP README](src/smc_gen/r_bsp/readme.txt) remain in place. A directory name alone does not establish the installed tool release, complete physical order code or supply.

## Read the port multiplexer, not an assumed connector pinout

![64-pin controller signal roles derived from source, not a wiring schematic](docs/images/pin-map.svg)

The [MTU pin initialization](src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4.c#L101-L123), [ADC0 pin initialization](src/smc_gen/Config_S12AD0/Config_S12AD0.c#L85-L99), [generated common pin setup](src/smc_gen/r_pincfg/Pin.c#L43-L89) and [driver ADC reads and compare writes](motor_module/Config_MOTOR/Config_MOTOR.c#L287-L344) establish the signal roles below. These are MCU port names, not fabricated header positions.

| Function | Port/peripheral | Path |
| --- | --- | --- |
| U-phase current | P40 / AN000 | S12AD.ADDR0 → u2_iu_ad |
| W-phase current | P42 / AN002 | S12AD.ADDR2 → u2_iw_ad |
| DC link | P43 / AN003 | S12AD.ADDR3 → u2_vdc_ad |
| V-phase current | No independent measurement | V = −(U + W); unavailable raw field is 0xFFFF |
| Extra ADC | P52 / AN200 | S12AD2.ADDR0; board VR read is commented out |
| First MTU pair | P71 MTIOC3B / P74 MTIOC3D | Compare MTU3.TGRB, buffer TGRD (W duty) |
| Second MTU pair | P72 MTIOC4A / P75 MTIOC4C | Compare MTU4.TGRA, buffer TGRC (V duty) |
| Third MTU pair | P73 MTIOC4B / P76 MTIOC4D | Compare MTU4.TGRB, buffer TGRD (U duty) |
| ICS communications | PB2 TXD6 / PB1 RXD6 | [channel 0x61](app/cfg/r_app_control_cfg.h#L48-L60), [RX26T ISR selection](app/rmw/r_app_rmw.h#L208-L228) |
| LEDs | P21 LED1, P20 LED2 | [GPIO and LED operations](src/smc_gen/Config_PORT/Config_PORT.c#L43-L106) |

The software phase assignment follows the compare buffer writes, but the code does not establish actual high/low gate-driver inputs, external inversion, connector positions or PCB routing. It is not a direct gate-wiring diagram. MTU TOCR2 selects initial-low/active-high output conventions; verify the actual driver logic.

The [inverter configuration](motor_module/cfg/r_motor_inverter_cfg.h#L37-L76) selects IHM16M1, not the MCILV1 values in the same file, with a software ADC reference of 3.3 V. The generated [BSP MCU VCC setting](src/smc_gen/r_config/r_bsp_config.h#L558-L565) and .scfg declare 5 V. **Those are different physical quantities**, and they do not by themselves establish the actual ADC reference on a custom board. Verify its supply, AVCC/AVSS, VREF path, current amplifier reference and actual gain; also ensure every analog signal remains within the device's applicable input limits. Changing a software Vref constant does not alter the physical reference.

## Turn hexadecimal counts into an actual current number

During [R_MOTOR_DRIVER_ParameterUpdate](motor_module/driver_rx/r_motor_driver.c#L87-L105), the driver calculates current and bus voltage per ADC digit:

```text
ADC input voltage/count = 3.3 / 4095 = 0.805861 mV/count
I/count = 3.3 / (4095 × 0.33 × 1.53) = 1.596080 mA/count
Vdc/count = 3.3 / 4095 × 16 = 12.893773 mV/count

Iu_raw = (1932 − ADDR0) × I/count
Iw_raw = (1932 − ADDR2) × I/count
Vdc    = ADDR3 × Vdc/count
```

4095 comes from [Config_MOTOR.h](motor_module/Config_MOTOR/Config_MOTOR.h#L246-L251), and 0x78C / the 0x781 comment from [r_motor_module_cfg.h](motor_module/cfg/r_motor_module_cfg.h#L51-L65). These are project choices, not mandatory definitions for every 12-bit ADC. The current convention is **zero code minus ADC count**: do not assume the same polarity when swapping a front end. See [the actual conversion](motor_module/driver_rx/r_motor_driver.c#L117-L128).

![Calculated current-versus-ADC slopes for two fixed baselines, not captured data](docs/images/adc-offset.svg)

If the raw count at zero current were the 0x781 noted in the comment:

| Fixed zero | Decimal | Calculated current for count 1921 before runtime correction |
| --- | ---: | ---: |
| Common midpoint assumption 0x800 | 2048 | +202.702 mA |
| Project macro 0x78C | 1932 | +17.557 mA |
| Hypothetical 0x781 from comment | 1921 | 0 mA |

The two recorded codes differ by 11 counts, equivalent to about 8.865 mV at the ADC input under the configured conversion and 17.56 mA after scaling through the shunt/amplifier. It does not mean that this current actually flowed in the motor. Likewise, 1921 is about 1.548 V, 1932 about 1.557 V under the configured scale, not multimeter measurements.

A separate synthetic example: set ADDR0=1860, ADDR2=1980, ADDR3=1861.

| Quantity | Calculation before runtime offset removal |
| --- | ---: |
| U=(1932−1860)×1.59608 mA | +0.114918 A |
| W=(1932−1980)×1.59608 mA | −0.076612 A |
| V=−(U+W) | −0.038306 A |
| Vdc=1861×0.01289377 | about 23.995 V |

If U and W carry equal positive errors, the reconstructed V error is their negative sum. Having three numbers that add to exactly zero merely demonstrates the reconstruction identity; **it does not establish correct current zeros**. Preserve both raw counts, converted values and offset-corrected values to see the difference.

## Why calibrate again at startup?

Follow [CurrentInterrupt](motor_module/sensorless_vector_rx/r_motor_sensorless_vector_api.c#L363-L475) and [OffsetCalibration](motor_module/current_rx/r_motor_current_api.c#L452-L487).

1. The RUN activation action resets the state, writes equal 50% duty requests and enables PWM (see [state machine action](motor_module/sensorless_vector_rx/r_motor_sensorless_vector_action.c#L46-L58)).
2. Each ADC0 scan-end interrupt reads U/W/Vdc, converts both measured phases, removes the runtime corrections, reconstructs V, then checks software current/voltage/speed errors.
3. In RUN, while the offset flag is clear, it requests identical neutral duties and executes offset calibration. Once the flag is set, it runs CurrentCyclic and updates U/V/W modulation duty.
4. The speed loop waits for the offset flag in INIT before entering BOOT, then DRIVE according to reference state (see [speed interrupt](motor_module/sensorless_vector_rx/r_motor_sensorless_vector_api.c#L285-L355)).

These two offsets are not redundant. The fixed code is in ADC counts and gives the initial scaling a meaningful baseline; the runtime average removes the remaining channel-specific offset in amperes. An averaged A value cannot be pasted back into the hexadecimal macro.

Inspect the precise counting logic: it increments the counter first. When the counter reaches `u2_offset_calc_time`, the function sets the flag and divides the sum by the target count; otherwise it adds the current sample. The sums and counter are initially zero ([initialization](motor_module/current_rx/r_motor_current_api.c#L55-L68)). Consequently the default 512 means **512 calls, but only the first 511 samples contribute to a sum that is divided by 512**. With a constant +17.55688 mA input, no missed calls and the default setting, the calculation yields an offset of about 17.52259 mA and a remainder of about 34.29 µA (not a claim that the ADC resolves this). A target of 1 would mark completion on the first call without accumulating a sample. This is a boundary case, not permission to use arbitrary GUI values as valid calibrations.

This is the algorithm as written, not an asserted field fault or verified production fix. Equal neutral duty requests do not prove zero physical current: rotor motion, freewheeling paths, external bias, noise and sampling phase can contaminate the average. In particular software protection runs before collecting the next offset sample, so early samples with uncorrected residual can feed protection thresholds. Do not bypass protection for calibration.

## Follow one control tick without trusting the project title

![Conceptual MTU triggering, ADC scan end, current control and offset counting](docs/images/control-timing.svg)

Actual peripheral setup is through the [generated hardware-setup path](src/smc_gen/general/r_cg_hardware_setup.c#L67-L98), including S12AD2, CMT0, IWDT, POE, MTU3/4 and S12AD0. The historical MTU/ADC initialization body in `motor_module/Config_MOTOR/Config_MOTOR.c` is inside `#if 0`. The active two-shunt wrapper handles PWM output gating, duty writes and ADC reads/start; its StartTimerCount calls the generated MTU Start. Do not maintain two independent initialization copies.

| Parameter | Actual register/macro | Calculation |
| --- | --- | --- |
| MTU clock | 120 MHz, divide by 1 | 8.333 ns/count |
| Half-carrier | MTU.TCDRA/TCBRA=0x0BB8=3000 | nominal roundtrip 2×3000/120 MHz=50 µs, 20 kHz |
| Dead time | TDDRA=0x00F0=240 | 240/120 MHz=2 µs |
| MTU3 initial counter / mode | TCNT=240, MTU3.TMDR1 has CMT2 and BFA/BFB buffers | mode-2 generated macro describes transfer at trough; buffers enabled |
| ADC trigger | MTU4.TADCORA=2, UTAE enabled, DTAE disabled | up-count match request; not two distinct sampling windows |
| ADC0 | ADSTRGR=0x0900 (TRG4AN), single scan, 12-bit right-aligned; S/H AN000/AN002; ADDISCR unused; sampling state 0x1B | 27 is a configured state count, not 27 µs; ADC clock macro 60 MHz |
| ADC0 ISR | S12ADI priority 12 | nominal 20 kHz current loop, not an MTU interrupt handler |
| CMT0 | PCLKB/8; CMCOR=0x0EA5=3749; priority 11 | (3749+1)×8/60 MHz=500 µs, 2 kHz speed control |
| ICS watchpoint | Counter incremented then compared >5 | one call every six ADC IRQs, nominal 300 µs; not guaranteed complete serial frames |

See [mode/trigger definitions](src/smc_gen/general/r_cg_mtu3.h), [MTU configuration](src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4.c#L42-L99), [register constants](src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4.h#L29-L40), [ADC0](src/smc_gen/Config_S12AD0/Config_S12AD0.c#L42-L84), [ADC0 ISR](src/smc_gen/Config_S12AD0/Config_S12AD0_user.c#L57-L68), [CMT0](src/smc_gen/Config_CMT0/Config_CMT0.c#L42-L75), [compare constant](src/smc_gen/Config_CMT0/Config_CMT0.h), [speed ISR](src/smc_gen/Config_CMT0/Config_CMT0_user.c#L57-L67), [ICS counter](app/rmw/r_app_rmw.c#L317-L341).

512 calibration calls × 50 µs is a nominal 25.6 ms allocation; strictly the first to last call spans 511 intervals and the phase of RUN entry is unknown. There is no 512 ms wait in this function. Do not blindly convert using the variable's "/ 100 us" comment. The module macro `MOTOR_MCU_CFG_AD_SAMPLING_CYCLE` is 6+39=45 cycles and the 60 MHz macro gives 0.75 µs as a software sampling-time calculation; this has a different meaning from the generated ADC state value 0x1B. Real aperture duration, total conversion latency and the two-phase valid measurement window require manual/register/waveform confirmation.

The current controller converts duty to compare counts in [BldcDutySet](motor_module/driver_rx/r_motor_driver.c#L166-L178):

```text
compare = uint16_t(3000 × (1 − duty) + 240 × 0.5)
duty=0.5 → compare=1620=0x0654
duty=0.4 → compare=1920=0x0780
```

This is the software compare result, not a statement of a precisely 40% high waveform at a scope probe. Dead time, polarity, buffer transfer and output permission all affect physical PWM. Equal compare values at startup are nominal neutral requests, not proof of zero phase current or valid gate states.

## Sensorless control is more than PWM: dq, protection, and live tuning

[R_MOTOR_CURRENT_CurrentCyclic](motor_module/current_rx/r_motor_current_api.c#L383-L444) ties together bus voltage, Id/Iq references, UVW-to-dq transform, BEMF/angle update, current PI, decoupling, voltage-vector limit, dq-to-UVW, voltage-error compensation and SVPWM. [Angle estimation](motor_module/current_rx/r_motor_current.c#L332-L375) uses the PLL in its speed PI state, or integrates open-loop speed otherwise. Estimated RPM is not an encoder measurement.

The [default motor profile](motor_module/cfg/r_motor_targetmotor_cfg.h#L40-L63) is MOONS' R42BLD30L3: four pole pairs, R=1.3 Ω, Ld=Lq=1.3 mH, ψ=0.01119 Wb, J=3.666×10⁻⁶ kg·m², rated current 1.67 Arms and maximum command 2400 rpm. The [module settings](motor_module/cfg/r_motor_module_cfg.h#L83-L174) set the current/speed natural frequencies to 300 Hz and 3 Hz, BEMF observer to 1000 Hz and PLL to 20 Hz, with damping ratios 1. Initial Id reference 0.3 A, ID state switching conditions 600/400 rpm, 10° phase-error threshold and 25 ms open-loop-to-sensorless transition; speed slew limit 1000 rpm/s. These are defaults, **not validated tuning for any substitute motor**. RMW may replace runtime parameters.

The initialization phase-current threshold is `min(1.67 × √2 × 1.5, 2.5)=2.5 A` ([limit calculation](motor_module/sensorless_vector_rx/r_motor_sensorless_vector_manager.c#L458-L472)). The software also checks Vdc >45 V / <7 V and 4500 rpm overspeed ([protection](motor_module/sensorless_vector_rx/r_motor_sensorless_vector_protection.c#L73-L180)). The maximum speed command is 2400 rpm; 60 V and 21.4 A are unused MCILV1 branch values. POE3 configures six MTU output-level detection routes and an OEI1 group BL1 callback. External POE8/9/10/12 inputs are disabled in [POE configuration](src/smc_gen/Config_POE/Config_POE.c#L42-L81); the repository does not prove a wired external comparator or fast, independent overcurrent shutdown. The [POE callback](src/smc_gen/Config_POE/Config_POE_user.c#L50-L61) invokes error handling, then POE Stop/Start; the [error action](motor_module/sensorless_vector_rx/r_motor_sensorless_vector_action.c#L108-L119) calls PWMControlStop. Software stop disables TOERA and sets GPIO low via PMR clear ([implementation](motor_module/Config_MOTOR/Config_MOTOR.c#L245-L273)), not a blanket guarantee of safe gate outputs on any external inverter.

The default UI is Motor Workbench. The main loop copies com variables using a write handshake; the subsequent ADC interrupt RMW handler applies parameters and commands ([main](app/main/r_app_main.c#L63-L172), [RMW handshake](app/rmw/r_app_rmw.c#L230-L308), [IRQ handler](app/rmw/r_app_rmw.c#L317-L341)). ICS2 selects priority 6, BRR=251, mode=1 ([header](app/rmw/r_app_rmw.h#L65-L72)). Its actual baud interpretation depends on the closed binary library's mode and clock, so 251 alone is not a verified baud rate. The saved [variable map](app/rmw/var.csv) exposes `com_u2_offset_calc_time`, `g_st_cc`, `g_st_driver`, `g_st_sensorless_vector`, `com_f4_ref_speed_rpm`, among others. Those addresses belong to the associated build; import the corresponding current MAP when using Analyzer. The board UI's VR/SW1/SW2 reads are commented out, returning uninitialized locals or lacking returns ([board control](app/board_ui/r_app_board_ui_ctrl_rx26t_mcilv1.c#L35-L76), [GPIO](src/smc_gen/Config_PORT/Config_PORT.c#L55-L70)); switching to Board UI will not give a verified working knob and button interface.

## Reproduction: observe low-risk signals before debating the algorithm

**This is a proposed test sequence, not a report of completed bench testing.** Before any powered stage work, establish bench isolation, grounding, auxiliary supply, independent physical protection and motor restraint; obey device electrical limits. Avoid using breakpoints to halt motor firmware while a drive is active.

1. Import the existing .project/.cproject into e² studio, verify compiler, exact device, generated component and linking-library versions. Preserve the current source and old generated artifacts before regenerating; do not overwrite custom user sections. The old [src/smc_gen/Config_MOTOR/subdir.mk](HardwareDebug/src/smc_gen/Config_MOTOR/subdir.mk) references a directory absent from the current tree; the [custom Config_MOTOR](motor_module/Config_MOTOR) is under motor_module. Rebuild cleanly after regenerating dependencies rather than editing old objects or .mot.
2. With inverter outputs physically inhibited and no phase current, observe ADDR0/ADDR2 and measure real zero-current reference, front-end gain and ADC reference. Never disable protection merely to get around a DC-link undervoltage flag. Static inhibited ADC observation and the normal RUN offset phase are distinct test conditions and need separate safe procedures.
3. Record independently sampled values from each measured phase to determine mean and deviation, not a single 0x781 value. Distinguish `g_st_driver.f4_ad_crnt_per_digit`, fixed zero count and `g_st_cc.f4_offset_iu` / `f4_offset_iw`. Check actual DC link voltage against ADDR3 to assess the scale factor 16 and software 3.3 V conversion.
4. Correlate interrupt markers, ADC results, `u2_crnt_offset_cnt` and `u1_flag_offset_calc` to verify actual valid calls, elapsed time and protection input. Establish logging cadence; six-interrupt ICS watchpoint calls cannot substitute for complete 20 kHz data.
5. Independently verify actual PWM outputs, physical polarity and inhibit/fault behavior under safe isolated conditions before controlled motor tuning. Capture synchronous current, actual/estimated speed, Vdc, PWM and fault flags for a real comparison with the calculations here.

## What is in main, what is archived, and what is still proposed?

- The [HardwareDebug MAP](HardwareDebug/RX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1.map#L1-L180) is a CC-RX 3.05.00 linker record dated 2026-01-18: RAMDATA 0x263B=9787 B, ROMDATA 0x8A1=2209 B, PROGRAM 0x55F7=22007 B (section totals, not total physical memory headroom). It contains historical paths and libraries. The saved [MOT](HardwareDebug/RX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1.mot) is an archived output too. No new build or hardware download was done to prove correspondence to the current source.
- The [RMW directory](app/rmw) contains .rmt, .map, var.csv and the ICS2 binary, which are workspace/symbol/debug materials rather than raw ADC waveforms. The checked-in linker options also require BEMF observer, voltage-error comp, flux weakening, open-loop damping and open-loop-to-sensorless libraries: six including ICS2. Readable source and interface files are under [current_rx](motor_module/current_rx), [speed_rx](motor_module/speed_rx); the [historical linker command](HardwareDebug/LinkerRX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1.tmp) lists these dependencies.
- [PR #1](https://github.com/TigerSillion/RX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1_26TF_64PIN_ADCOFFSET/pull/1) proposes a Windows WPF/.NET 8 GUI scaffold, [PR #2](https://github.com/TigerSillion/RX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1_26TF_64PIN_ADCOFFSET/pull/2) a modular debug protocol, and [PR #3](https://github.com/TigerSillion/RX26T_RMW_ICS_MTU_GPT_Sensorless_IHM16M1_26TF_64PIN_ADCOFFSET/pull/3) C replacements for binary libraries. All were open/unmerged at the time of review. Those proposed files are absent from main, and the PR test notes do not establish a full target build or a board result. Do not treat the proposed features as currently running firmware.

Existing Renesas copyrights, SPDX and original notices remain unchanged (for example, [generated MTU source](src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4.c#L1-L12) and [driver source](motor_module/driver_rx/r_motor_driver.c#L1-L28)). Follow the original licensing terms for any existing binary libraries; these docs do not grant new rights or imply redistribution permissions. This is source reading and offline calculation; a real offset capture, physical motor run and board-specific verification are still needed.
