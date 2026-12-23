# `v3_amoled_90key` 主板接口与 `RP2040` 引脚分配基线

> 更新日期：2026-12-24  
> 对应工程：[v3_amoled_90key.kicad_pro](./v3_amoled_90key.kicad_pro)  
> 配列事实来源：[../../reference/kle_v3_90key.json](../../reference/kle_v3_90key.json)（**90 键**）  
> 核心架构：`RP2040`（有线单模）+ `6×18` 直观矩阵 + `SK6812 MINI-E` 反贴 RGB + `SL2.1A` USB 2.0 Hub + 双 `SH1.0 4-pin` + 独立 Type-C 子板（Unified Daughterboard）

---

## 1. `RP2040` GPIO 分配总表（`27 / 30` 已用，余 `3` 脚）

| GPIO | 功能 / 网络名 | 方向 / 说明 | 备注 |
| :--- | :--- | :--- | :--- |
| `GP0` | `UART0_TX` | 输出 → `SH1.0` UART | 接屏幕右侧原装 `UART (SH1.0)` 的 `RXD` |
| `GP1` | `UART0_RX` | 输入 ← `SH1.0` UART | 接屏幕右侧原装 `UART (SH1.0)` 的 `TXD` |
| `GP2` | `RGB_DATA` | 输出（PIO） | 串接 90 颗 `SK6812 MINI-E`；链尾预留铝桥扩展焊盘（DNP）；建议串 `330Ω` 电阻并留意首颗 `3.3V→5V` 逻辑高电平余量 |
| `GP3` | `ROW0` | 矩阵行 0（`18` 键） | `M1, M2, Esc, F1–F12, PrtSc, Pause/Break, Delete` |
| `GP4` | `ROW1` | 矩阵行 1（`17` 键） | `M3, M4, \`, 1–0, -, =, Backspace(2u), Home` |
| `GP5` | `ROW2` | 矩阵行 2（`15` 键） | `Tab(1.5u), Q–P, [, ], \(1.5u), PgUp` |
| `GP6` | `ROW3` | 矩阵行 3（`14` 键） | `Caps(1.75u), A–L, ;, ', Enter(2.25u), PgDn` |
| `GP7` | `ROW4` | 矩阵行 4（`14` 键） | `LShift(2.25u), Z–M, ,, ., /, RShift(1.75u), ↑, End` |
| `GP8` | `ROW5` | 矩阵行 5（`12` 键） | `Ctrl, Win, Alt, Space_L(2.75u), Space_M(2.25u), Space_R(1.25u), Alt, Fn, Ctrl, ←, ↓, →` |
| `GP9`–`GP26` | `COL0`–`COL17` | 矩阵列 0–17（共 `18` 脚） | 物理 1:1 对齐；二极管方向默认 `COL2ROW`（原理图内统一标注） |
| `GP27` | `SPARE_0`（ADC1） | 预留未用 | 可引出测试焊盘（`TP`） |
| `GP28` | `SPARE_1`（ADC2） | 预留未用 | 可引出测试焊盘（`TP`） |
| `GP29` | `SPARE_2`（ADC3） | 预留未用 | 可引出测试焊盘（`TP`） |

### 专用非 GPIO 引脚（按 RP2040 硬件设计指南）
- `USB_DM` / `USB_DP`：接 `SL2.1A` 下行口 1（**必须串接 `27Ω` 匹配电阻**）
- `QSPI_*`：外接 NOR Flash（如 W25Q16JV / W25Q128JV，最终按立创基础库/常备库选型）
- `XIN` / `XOUT`：`12 MHz` 无源晶振 + 匹配电容
- `RUN`：轻触复位按键到 `GND`（配合 `BOOTSEL` 按钮进 UF2 烧录模式）
- `SWCLK` / `SWDIO`：`J5`（当前 PCB 为 `B.Cu (156.5, 105.6)` `1×3 2.54 mm` 直插排针封装 `PinHeader_1x03_P2.54mm_Vertical`；因前沿底壳净空仅 `+3.63–4.56 mm`，打样前需改为纯测试焊盘或标 `DNP`）

*(布局阶段若为理顺 QFN-56 周边走线需微调个别 `COL`/`ROW` 对应的 GPIO 编号，可直接同步更新本表与 QMK `info.json`。)*

---

## 2. 外部接口定义（主板连接器清单）

### 2.1 `J1`（`J_DB`）：独立 Type-C 子板接口（Unified Daughterboard，JST-SH `4-pin`）
统一使用 **1:1 直通线（`1↔1, 2↔2, 3↔3, 4↔4`，淘宝常称“反向插头线”；禁用两头卡扣同朝上的“同向线”）**，对接 Unified Daughterboard C3/C5（`1:VBUS, 2:D-, 3:D+, 4:GND`）。

| Pin | 网络名 | 说明 |
| :---: | :--- | :--- |
| 1 | `VCC` (`+5V_MAIN`) | **直供主控 LDO、RGB 与屏幕 `5V`（不经 Hub 限流）** |
| 2 | `USB_HOST_DM` | 接 `USBLC6-2SC6` ESD → `SL2.1A` 上行 `DM` |
| 3 | `USB_HOST_DP` | 接 `USBLC6-2SC6` ESD → `SL2.1A` 上行 `DP` |
| 4 | `GND` | 粗铜皮接 `In1.Cu` 完整地平面 |

> 注：标准 Unified Daughterboard（S1/C3 等）通常自带 `5.1kΩ` CC 下拉电阻与 ESD 保护；**`B.SilkS` 需在 `pad 1` / `pad 4` 铜皮旁直接标清 `1:5V` / `4:G`**（`B.Cu` 背面视角下 `J1` 的 `pad 1` 在右侧）。

### 2.2 `J2`（`J_UART`）：主副板 UART 直连（主板左翼下沿 `B.Cu (-5.3, 36.8)`，`SH1.0 4-pin`）
统一使用 **1:1 直通线（`1↔1`）**，直连微雪 `ESP32-S3-Touch-AMOLED-2.41` **`V2.0 / Rev2.0`** 右侧原装 `UART (SH1.0)`（`J4`）（`J2` 位于 `x < 33.275`，与屏幕同处隔墙左侧腔体，直接从左翼下沿走线至屏幕，无需穿过 `Y ∈ [-36, -16]` 隔墙缺口）。

> ⚠️ **关键勘误（已对照官方 `ESP32-S3-Touch-AMOLED-2.41-Schematic-V2.0.pdf` 与实板背面丝印核实）**：微雪 Altium 原理图把 `J4`/`J5` 的脚号 `1–4` 反标了！按 JST/KiCad `SM04B-SRSS-TB` 物理标准（从开口往里看 Pin 1 在左），实板背面 `UART` 丝印从上到下为 `GND / 3V3 / TXD / RXD`，真实物理脚序为 **`1:GND, 2:3V3, 3:TXD, 4:RXD`**（与 `J5` I2C 符合 Qwiic 标准 `1:GND, 2:3V3, 3:SDA, 4:SCL` 一致）。

| Pin | 主板信号 | 对端（微雪 `J4` 物理 JST 脚） | 备注 |
| :---: | :--- | :--- | :--- |
| 1 | `GND` | `1: GND` | 共地参考（与电源地汇合） |
| 2 | `NC`（不接） | `2: 3V3` | **悬空防反灌！**禁止把主板电源或 GPIO 接入 |
| 3 | `UART0_RX_J2` ← `R8(1k)` ← `GP1` | `3: TXD`（`GPIO43` 经 `499Ω` `R14`） | **交叉连接**（`R8` 限流防反灌；ESP32-S3 启动输出 `115200` ROM 日志） |
| 4 | `UART0_TX_J2` ← `R7(1k)` ← `GP0` | `4: RXD`（`GPIO44`） | **交叉连接**（`R7` 限流防误接/反灌） |

*(布局时请在 `J2` 实际 `pad 1`/`pad 4` 旁标清 `1:GND 2:NC 3:RX 4:TX`；`J2` 在 `B.Cu` 旋转了 `180°`，`pad 1` 方向与 `J1` 相反。)*

### 2.3 `J3`（`J_AMOLED_USB`）：副屏 USB + 供电（主板左翼下沿 `B.Cu (3.1, 36.8)`，`SH1.0 4-pin`）
使用低矮 **90° 弯针 / 扁平柔性飞线**接到微雪屏左侧 `34-pin` 排母丝印引出的 **`5V / GND / 19(USB D_N) / 20(USB D_P)`**（**严禁在 `34-pin` 排母上竖插普通杜邦母座**）。

> ⚠️ **严禁双供电**：微雪 `34-pin` 的 `5V` 直连板载 `D2`（`MBR230LSFT1G`）阳极，在主板 `J3` 供电的同时**严禁**再插微雪侧边 Type-C。

| Pin | 主板信号 | 对端（`34-pin` 排母） | 备注 |
| :---: | :--- | :--- | :--- |
| 1 | `+5V_MAIN` | `5V` | 主板粗铜皮直供，**不经 `SL2.1A` 限流** |
| 2 | `USB_SCR_DM` | `19` (`D_N`) | 接 `SL2.1A` 下行口 2 `DM`（差分走线） |
| 3 | `USB_SCR_DP` | `20` (`D_P`) | 接 `SL2.1A` 下行口 2 `DP`（差分走线） |
| 4 | `GND` | `GND` | 粗铜皮接地 |

### 2.4 `J4`（`J_BRIDGE_RGB_DNP`）：铝桥灯条预留口（主板左翼 `B.Cu (-7.8, 29.8)`，`SH1.0 3-pin`，默认 `DNP`）
| Pin | 主板信号 | 说明 |
| :---: | :--- | :--- |
| 1 | `VCC` (`+5V_MAIN`) | 供电预留 |
| 2 | `LEDOUT` (`RGB_CHAIN_OUT`) | 接第 90 颗 `SK6812 MINI-E` 的 `DOUT` |
| 3 | `GND` | 地 |

---

## 3. 物理叠层与关键机械约束备忘（4 层 `1.6 mm` FR-4 沉金）

- `F.Cu`：信号 / 矩阵走线（轴体与卫星轴机械定位面，无 SMT 贴片器件）
- `In1.Cu`：**完整 `GND` 参考平面**（USB 差分线下方严禁跨分割）
- `In2.Cu`：**`+5V_MAIN` 电源平面**（保障 RGB 与 AMOLED 供电低阻抗）
- `B.Cu`：**全部 SMT 器件统一单面布局**（含 `RP2040`、`W25Q16JVSS`、`SL2.1A`、`AP2112K-3.3`、`USBLC6-2SC6`、晶振、阻容、`J1–J4`、`SW91/SW92`、热插拔轴座焊盘、`1N4148W`、`SK6812 MINI-E` 反贴开窗，符合嘉立创经济型单面 SMT；另有 `J5` 调试排针位）
- 倒 L 内拐角圆角 **`R2–R3 mm`**，PCB 外框相对定位板内缩 **`0.5–1.0 mm`**
- 挂载方式：**`Top Mount`**（`3.50 mm` 叠层，左上 `M1–M4` 悬臂区加固定孔）
- 重点避让：`LShift (2.25u)` 卫星轴与 `1.80 mm` 内隔墙、右侧 `USB-C`（`0.89 mm` 余量）

---

## 4. 坐标系换算速查（详见 [../../README.md](../../README.md#36-四套坐标系定义与换算公式实测误差-0000-mm)）

> 原点约定：`KiCad (0, 0)` = `SW1 (M1)` 轴座中心（`+X` 右，`+Y` 下，`mm`）；`DXF` 与 `KLE` 原点 = `M1` 外框左上角（`DXF +Y` 上，`KLE +Y` 下且 `1u = 19.05 mm`）；`Blender Deck_Tilted` 原点 = 外壳局部中心（`+Y` 上，`mm`）。

```text
Blender X = KiCad x − 166.305        KiCad x = Blender X + 166.305
Blender Y = 47.365 − KiCad y         KiCad y = 47.365 − Blender Y
DXF X_kicad = X_dxf − 9.525          X_dxf   = KiCad x + 9.525
DXF Y_kicad = −Y_dxf − 9.525         Y_dxf   = −KiCad y − 9.525
KiCad x = KLE_cx_u × 19.05 − 9.525   KiCad y = KLE_cy_u × 19.05 − 9.525
```

- 基准核验：`SW1 = (0, 0)`、`SW79 = (47.244, 95.250)`、`plate_v3_90key_final.dxf` 的 8 个 `Ø2.2 mm` 孔与 `MH1–MH8` 偏差均为 `0.000 mm`；`Edge.Cuts` 相对定位板四边内缩 `0.825–0.836 mm`。
