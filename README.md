# MicroDuck S288 · PCB

[整机项目](https://github.com/ZhangStudyLife/microduck-s288) · [Zero 3W 板端软件](https://github.com/ZhangStudyLife/microduck-zero3w)

这里维护 Radxa Zero 3W 的 HAT 扩展板，并锁定配套的 AT32F405 IMU 硬件版本。两块板都使用 KiCad 10。

| 电路板 | 从仓库根目录打开 | 版本管理 |
| --- | --- | --- |
| [Zero 3W HAT V2](hat/) | `hat/MicroDuck_Hat_Zero3W.kicad_pro` | 本仓库直接维护原理图、PCB、设计规则和工程库 |
| [AT32F405 IMU V2](imu) | `imu/hardware_V2/AT32F405_IMU_V2.kicad_pro` | Git 子模块，取自 `hardware/v2-23mm` 分支 |

> **投板前请注意**　HAT V2 当前有 3 处铜间距小于设计规则的 0.2000 mm，详见下方检查记录。

## 获取工程

```sh
git clone --recurse-submodules https://github.com/ZhangStudyLife/microduck-s288-pcb.git
cd microduck-s288-pcb
```

已经克隆整机仓库时，直接进入 `pcb/` 即可。如果 `imu/` 为空，在此执行 `git submodule update --init --recursive`。

### Zero 3W HAT V2

保留 `hat/` 下的库表、`Zero3W_HAT.kicad_sym` 和 `Zero3W_HAT.pretty/` 的相对位置。用浏览器打开本地 [交互式 BOM](hat/bom/ibom.html) 可以按元件位号查找焊接位置。

### AT32F405 IMU V2

本项目使用 **23 × 23 mm** 的板框，四个 Ø2.2 mm 非金属化安装孔的中心距为 **18 × 18 mm**。旧版同样叫 V2，板框为 18.6 × 18.6 mm，孔距为 14.2 × 14.2 mm。设计支架时请按当前子模块中的板图定位。

这次改版为 LSM6DSV16X 使用手焊封装，Q1 换为 CJ2302（SOT-23），R7 和 R8 分别为 330 Ω 和 10 kΩ。完整变更见 [IMU 硬件提交](https://github.com/ZhangStudyLife/AT32F405_IMU/commit/e6c3a059f5506950658a913a40a348574ea0cd78)。

## 入库检查

使用 KiCad 10.0.6 重新填充铜区并检查原理图与 PCB 的一致性。两块板均未报告未连接项或图板不一致。IMU 未报告 DRC 违规，HAT 有以下 3 处间距错误。

| HAT 走线 | 相邻过孔 | 过孔中心 X, Y（mm） | 实际间距 |
| --- | --- | --- | --- |
| `/5V_PERIPH` 正面 | `/5V_SOC` | 135.66, 112.35 | 0.1450 mm |
| `/5V_PERIPH` 正面 | `/VBAT` | 135.66, 113.4875 | 0.1450 mm |
| `/3V3_AUX` 背面 | `/3V3_IMU` | 135.66, 110.075 | 0.1904 mm |

在本仓库根目录复查，报告写入本地文件。检查不会保存重填后的板图。

```sh
kicad-cli pcb drc --all-track-errors --schematic-parity --refill-zones -o hat-drc.rpt hat/MicroDuck_Hat_Zero3W.kicad_pcb
kicad-cli pcb drc --all-track-errors --schematic-parity --refill-zones -o imu-drc.rpt imu/hardware_V2/AT32F405_IMU_V2.kicad_pcb
```
