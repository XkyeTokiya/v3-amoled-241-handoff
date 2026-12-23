# 90 键定制键盘 v3（AMOLED-2.41 压框藏边版）标准开发工作流与 TODO 清单

> 建立日期：2026-12-23  
> 唯一事实来源：[README.md](./README.md) · 配列输入：[reference/kle_v3_90key.json](./reference/kle_v3_90key.json) · 工具链：`KiCad 10.0.9` + `Konnect-EDA v0.25.0` + `kbplacer` + `JLCPCB Tools` + `Fabrication Toolkit`

---

## 一、正常的工作流与工具分工

不要让 AI 一上来“从零盲画整块 90 键键盘 PCB”。最稳、返工最少的分工如下：

```text
实物卡尺复测 & 结构拍板（人工）
        ↓
KLE JSON → 定位板 DXF + 键盘矩阵底稿（ai03 / editor.keyboard-tools.xyz / kbplacer）
        ↓
原理图补全 + 引脚分配 + ERC 审查（KiCad GUI + Konnect MCP）
        ↓
封装核对 + 嘉立创 LCSC 选型（JLCPCB Tools / Konnect）
        ↓
PCB 板框/安装孔/卫星轴避让 + 外围器件摆放与布线（KiCad GUI + Konnect MCP）
        ↓
DRC + 供电/ESD/差分线复核 + 3D/结构干涉检查（KiCad + Konnect + Blender）
        ↓
一键导出 Gerber / Drill / BOM / CPL → 嘉立创打样 & SMT（Fabrication Toolkit / JLCPCB Tools）
        ↓
回板测试 → QMK/Vial + ESP32-S3 LVGL + Linux niri 守护进程
```

| 环节 | 主力工具 | 分工原则 |
| :--- | :--- | :--- |
| 实物尺寸与结构拍板 | 卡尺 + Blender + 人工 | 决定硬边界，PCB 必须服从最终实测值 |
| 定位板 DXF | `ai03 Plate Generator` + CAD 微调 | 直接由 [reference/kle_v3_90key.json](./reference/kle_v3_90key.json) 生成 |
| 90 键轴体/二极管/RGB 矩阵底稿 | `editor.keyboard-tools.xyz` 或 KiCad `kbplacer` | 机器精确算坐标，避免 AI 手算 90 颗键位出错 |
| 核心电路原理图、规则检查、物料排查、导出 | `KiCad 10` + `Konnect MCP`（先 `git init`！） | AI 擅长批量连线、引脚核对、ERC/DRC 复查、文档整理 |
| 精细走线、USB 差分、铺铜与物理避让 | `KiCad PCB Editor` 人工主导（Konnect 辅助） | 高频/电源/结构边缘走线最后必须人工目检 |
| 嘉立创下单文件 | `JLCPCB Tools` / `Fabrication Toolkit` | 务必在下单前打开嘉立创 DFM / SMT 预览核对极性与旋转角 |

---

## 二、分阶段 TODO 清单

### 阶段 0：工程初始化与环境基线
- [x] 安装原生 `KiCad 10.0.9` + `kicad-library 10.0.9`
- [x] 开启 KiCad IPC API（`编辑 → 首选项 → 插件 → 启用 KiCad API`）
- [x] 部署并验证 `Konnect-EDA v0.25.0` MCP Server（Antigravity 已连上 `ipc:///tmp/kicad/api.sock`）
- [x] 安装 KiCad PCM 插件：`Konnect`、`JLCPCB Tools`、`Fabrication Toolkit`、`kbplacer`
- [x] 创建 KiCad 工程目录（[hardware/main-pcb/](./hardware/main-pcb/)），并已纳入主仓库直接版本管理（**每次让 AI 批量改板前先 commit 一次**）
- [ ] （可选）如后续要做副屏转接小板，单独建 `hardware/amoled-adapter/` 工程，与主 PCB 解耦
- [ ] 配置 `JLCPCB Tools` 首次拉取 LCSC 物料库（若直连超时，带代理环境变量启动 `kicad`）

---

### 阶段 1：实物复测与 3 个前置拍板（硬阻塞项）
> 这 3 项未定前，可以先画原理图，但**不要冻结 PCB 外框、螺柱孔位与铝桥区域**。

- [ ] **实物卡尺复测 `ESP32-S3-Touch-AMOLED-2.41`**：
  - [ ] 确认背面丝印为 **`Rev2.0`**（触摸中断脚 `GPIO3`，与 V1 固件不通用）
  - [ ] 实测“玻璃顶面 → PCB 背面 / 铜柱底端”尺寸，回填 `Deck_Tilted["amoled_glass_to_pcb_back_mm"]`
  - [ ] 核对 4 颗 M2 固定孔上下边距（官方图纸左下 `5.28` vs 右下 `5.18` 存在 `0.10 mm` 差异）
  - [ ] 更新 Blender 中 `Case_M2_Bosses` 高度（当前暂估前排 `8.34 mm`、后排 `14.11 mm`）
- [ ] **锁定内胆挂载方式**：
  - [x] 已拍板：**`Top Mount`**（`3.50 mm` 叠层，性价比最高且与当前 `.blend` 模型一致；左上 `M1–M4` 悬臂区增加固定螺丝孔）
- [ ] **拍板铝桥 `14.64 mm` 净空方案**：
  - [x] 已拍板：主板靠近铝桥边缘**预留 `RGB` 扩展焊盘 / 小座子（`5V / GND / DOUT`，默认 DNP）**——后续做真发光 `SK6812` 灯条可直接焊线，做黄铜铭牌或留白则不贴片零冲突
- [ ] **确认屏幕连接与走线方式**：
  - [x] 已拍板（结合 `0.89 mm` 隔墙余量与 `+5.65 mm` 限高）：**主走“主板左翼下沿双接口（`J2`/`J3`）”**——
    1. `J2`（`SH1.0 4-pin` UART，位于 `B.Cu (-5.3, 36.8)`）直连屏幕右侧原装 `UART (SH1.0)` 口（与屏幕同处左腔，无需穿过 `Y ∈ [-36, -16]` 隔墙缺口）；
    2. `SH1.0 4-pin`（USB：`5V / D- / D+ / GND`）接屏幕左侧 `34-pin` 的 `5V / GND / 19(D-) / 20(D+)`（使用低矮 **90° 弯针/扁平软线**，严禁竖插杜邦母座；完全避开右侧距隔墙仅 `0.89 mm` 的 `USB-C` 口）
- [ ] **复核金属外壳射频与加工公差**：
  - [ ] 视窗单边公差由 `0.25 mm` 按 CNC 阳极膜厚放宽至 `0.30–0.50 mm`
  - [ ] 决定是否需要为 `ESP32-S3` Wi-Fi/BLE 预留射频窗

---

### 阶段 2：定位板与 90 键矩阵底稿
- [x] 使用 [reference/kle_v3_90key.json](./reference/kle_v3_90key.json) 导入 `ai03 Plate Generator`，导出倒 L 型定位板原始稿（[hardware/plate/plate_v3_90key_raw.dxf](./hardware/plate/plate_v3_90key_raw.dxf)）并整理生成终稿 [hardware/plate/plate_v3_90key_final.dxf](./hardware/plate/plate_v3_90key_final.dxf)
- [x] 在定位板终稿 / 主 PCB 外框中落实 **4 项必改细节**（待 STEP→Blender 做最终 3D 复核）：
  - [x] `M4` 下方倒 L 内拐角已加 **`R2.5 mm` 圆角**
  - [x] 已在定位板与 PCB 同步增加 8 颗 `Ø2.2 mm` 安装孔（含左上 `M1–M4` 悬臂 `MH1/MH2`，偏差 `0.000 mm`；待外壳落位螺柱并核对 Top Mount 装配孔径）
  - [x] 已初核 5 颗 `2u` 卫星轴（`LShift 2.25u` 左侧座距 PCB 竖边约 `5.13 mm`、距隔墙约 `6.26 mm`）
  - [x] 主 PCB 外框相对定位板四边内缩 **`0.825–0.836 mm`**（满足 `0.5–1.0 mm` 规范）
- [x] 用 `editor.keyboard-tools.xyz` 导入 `kle_v3_90key.json` 生成 KiCad 初始工程并已迁入 `hardware/main-pcb/`（含 `90` 键 `Hotswap Kailh MX`、`90× D_SOD-123`、`90× SK6812MINI-E Reverse Mount`、`90× C_0603`、`5× Stabilizer_2.00u`、`109` 条预布线；ERC 仅剩预期的 `LEDIN/VCC/GND` 3 项未接驱动提示）
- [x] **最终确定矩阵拓扑**（物理 6 行实际键数为 `18 / 17 / 15 / 14 / 14 / 12`）：
  - [x] 已拍板：**`6×18` 直观矩阵（`24` GPIO）**，物理行列 1:1 映射、最稳最易排查（与 `editor.keyboard-tools.xyz` 默认输出一致）
  - `RP2040` 引脚预算核算：`6+18`（矩阵）+ `1`（`SK6812` RGB）+ `2`（`SH1.0` UART）= **`27 / 30` GPIO，剩余 `3` 个备用脚**

---

### 阶段 3：原理图设计与 ERC 检查（KiCad + Konnect MCP）
- [ ] **主控最小系统（`RP2040`）**：
  - [x] Flash（`W25Q16JVSS`）、`12 MHz` 晶振（`Y1`）、`3.3 V` LDO（`AP2112K-3.3`）、去耦电容（`C91–C103`）、复位/BOOT 按键（`SW91/SW92`）、SWD 调试焊盘（`J5`）已画完并过 ERC
  - [x] 锁定 `RP2040` 完整引脚分配表（见 [hardware/main-pcb/PINOUT.md](./hardware/main-pcb/PINOUT.md)）
- [ ] **按键矩阵与 RGB 灯效**：
  - [x] 90 × 凯华热插拔轴座 + 90 × `1N4148W` (`SOD-123`) 二极管（已核对 `ROW0–5` / `COL0–17` 全部连到 `U1`）
  - [x] 90 × `SK6812 MINI-E` 反贴 RGB + 90 × `0603` 去耦电容串联链路（`LEDIN` 经 `330Ω` 接 `GP2`，`LEDOUT` 接 `J4` 铝桥预留口）
  - [ ] 实际调试/核对：首颗 `SK6812` `3.3V→5V` 逻辑电平余量（如实测不稳定可改用电平转换/伪装二极管）
- [ ] **USB 拓扑与双芯一线通**：
  - [x] 板载 `SL2.1A`（`U4` + 外部 `12 MHz` 晶振 `Y2` + 内部 `3.3V/1.8V` 去耦）USB 2.0 Hub（1 上行接 `J1`，2 下行分别接 `RP2040` 经 `27Ω` 与 `J3`）
  - [x] 预留 `J3`（`SH1.0 4-pin`：`VCC / D- / D+ / GND`）接微雪屏左侧 `34-pin` 的 `5V / GND / 19(D-) / 20(D+)`（90° 弯针/扁平线）
  - [x] 预留 `J4` 铝桥 `RGB` 扩展口（`VCC / LEDOUT / GND`，DNP）
- [ ] **接口与保护电路**：
  - [x] `J1` 独立 Type-C 子板接口 + `USBLC6-2SC6` ESD 保护（`U5`）（已按 UDB `1:5V, 2:D-, 3:D+, 4:GND` 修正，统一 1:1 直通线）
  - [x] `J2` `SH1.0 4-pin` UART（已对照微雪 `ESP32-S3-Touch-AMOLED-2.41-Schematic-V2.0.pdf` 及实板丝印修正为 **`1:GND, 2:NC, 3:UART0_RX_J2(经R8=1k→GP1), 4:UART0_TX_J2(经R7=1k→GP0)`**，适配 1:1 直通线；注意微雪原理图 `J4` 脚号反标）
  - [x] `J4` 原理图已标 `dnp yes`（与 PCB `exclude_from_bom/pos/dnp` 一致）
  - [x] 晶振电容 `C104–C107` 已统一改为 `30pF`（`C1658`, C0G, Basic）匹配 `C9002` `CL=20pF`（后续量产可评估 `Y1` 换 `CL=10–12pF, ESR≤50Ω`）
  - [x] 核对电源路径：`VCC`（`+5V_MAIN`）直连 `J1`、`J3`、`J4` 与 90 颗 RGB，不经 `SL2.1A` 限流
- [x] **ERC 审查**：
  - [x] `kicad-cli sch erc --severity-error` 全工程 **0 Error**、`mcu-usb.kicad_sch` **0 未连引脚 / 0 重叠**、导出网表 **0 单脚悬空网络**

---

### 阶段 4：LCSC 选型与封装核对
- [x] 已为全部 **`314` 颗 SMT 贴片器件**绑定 LCSC 料号并同步至 PCB 与原理图（详见 [hardware/main-pcb/BOM_LCSC_DRAFT.md](./hardware/main-pcb/BOM_LCSC_DRAFT.md)，优先基础库）
- [ ] 区分 **机贴（SMT）** 与 **手焊 / 后焊（DNP in SMT 或仅焊孔）**：
  - [x] 机贴清单已归入 `B.Cu` 单面 SMT：`RP2040` 周边、阻容、`1N4148W`、`SK6812 MINI-E`（反贴）、`SL2.1A`、`USBLC6-2SC6`、`J1–J3`（`J4` 已标 `DNP`）
  - [ ] 确认凯华热插拔轴座是否交嘉立创机贴或自己手焊，并将 `J5` 改为纯焊盘或 `DNP`
- [ ] 核对所有自建/第三方封装的 1 脚标识与焊盘尺寸（尤其是 `SK6812 MINI-E` 镂空开窗、`SH1.0` 线序、卫星轴定位孔）

---

### 阶段 5：四层 PCB 布局、布线与 DRC
- [x] **叠层与设计规则（嘉立创 4 层 `1.6 mm` FR-4 沉金）**：
  - [x] 已设置叠层：`F.Cu`（信号/矩阵） / `In1.Cu`（完整 `GND` 平面） / `In2.Cu`（`VCC/+5V_MAIN` 电源平面） / `B.Cu`（全部 SMT 器件/RGB/轴座焊盘）
  - [x] 已配置 `Net Classes`（`Default`、`GND`、`Power_3V3`、`Power_5V`、`USB_Diff`；打样前需复核 `USB_Diff` 90 Ω 阻抗线宽）
- [x] **结构导入与对齐**：
  - [x] 已导入倒 L 型板框（`R2.5 mm` 内圆角、四边内缩 `0.825–0.836 mm`）
  - [x] 已放置 8 颗 M2 安装孔（`MH1–MH8`）与 5 颗卫星轴孔
  - [x] 已锁死 90 颗轴座、二极管、RGB 与去耦电容位置
- [ ] **核心器件摆放与布线（初版 4 层全连通布线已完成，待专项整改）**：
  - [x] 已完成 `B.Cu` 单面核心件摆放与初版全连通布线（`2786` 段走线、`803` 过孔、`In1.Cu`/`In2.Cu` 铺铜，0 未连网络）
  - [ ] 整改关键走线：手动短直重布 `Y1` 晶振、`+1V1` 内核电源、USB 2.0 差分对（同层+等长+90 Ω），并推开距 `SK6812` 铣槽 `< 0.20 mm` 的 `F.Cu` 行线
  - [ ] 补齐板名、版本号、日期丝印并清理丝印压铜/重叠/出板边（`J1–J3` 线序丝印已添加）
- [ ] **DRC 与干涉复核**：
  - [ ] 执行铺铜重建（`B`）与 KiCad DRC（`kicad-cli pcb drc`），清零未连接飞线、短路、间距错误
  - [ ] 导出 KiCad 3D 模型（STEP）导入 Blender，与外壳 / 屏幕 / `1.80 mm` 隔墙 / `LShift` 卫星轴做最终干涉复核

---

### 阶段 6：导出打样包与嘉立创下单复核
- [ ] 使用 `Fabrication Toolkit` 或 `JLCPCB Tools` 一键导出：
  - [ ] Gerber + Excellon 钻孔 zip
  - [ ] BOM（含 LCSC 编号）
  - [ ] CPL / Pick-and-Place 坐标文件
- [ ] 在嘉立创下单界面逐项核对：
  - [ ] 层数 `4`、板厚 `1.6 mm`、表面处理 **沉金（ENIG）**、阻抗/层压结构（如选 USB 差分参考）
  - [ ] **SMT 贴片预览图**（重点检查：`RP2040` 1 脚、`SL2.1A` 方向、`1N4148W` 阴极、`SK6812 MINI-E` 反贴正反与 1 脚、`USBLC6-2SC6`、`SH1.0` 朝向）
  - [ ] 确认板框切口与倒 L 内圆角无异常报警
- [ ] （同步）确认独立 Unified Daughterboard 采购/打样与连接线材（JST / `SH1.0 4-pin` 线长）

---

### 阶段 7：回板调试与软硬件联调
- [ ] **上电前万用表排查**：检查 `5V-GND`、`3V3-GND` 无短路后再上电
- [ ] **基础供电与枚举测试**：先测 `RP2040` 与 `SL2.1A` Hub 能否在 Linux 下 `lsusb` 正常枚举两颗 MCU
- [ ] **QMK + Vial 固件**：
  - [ ] 配置矩阵引脚、二极管方向、分裂空格与多 Layer
  - [ ] 逐键触发测试（含 `M1–M4`、分裂空格、全键无冲）
  - [ ] 配置 `SK6812 MINI-E` 灯光并限制最大亮度约 `50%` 防过流，接入 OpenRGB / Raw HID
  - [ ] 实现通过 `SH1.0` UART 推送 Layer / Caps Lock 状态
- [ ] **副屏 `ESP32-S3-Touch-AMOLED-2.41` (`Rev2.0`) 固件与 UI**：
  - [ ] 移除早期无线/电量占位，开发纯黑底 LVGL 界面
  - [ ] 开启显示与触控 `180°` 翻转，适配 `Rev2.0` 的 `GPIO3` 触摸中断
  - [ ] 实现打字防误触门控与屏幕顶栏触控快捷按键
- [ ] **PC 端轻量守护进程（Linux `niri`）**：
  - [ ] 监听窗口焦点 / 媒体信息，通过 USB 同步推送给副屏与键盘 Raw HID 灯光

---

## 三、常见防踩坑速查
- **别把 AI 当 Git**：每次让 Konnect 批量修改原理图或 PCB 前，先 `git commit -m "checkpoint: ..."`。
- **别让 AI 手写 90 颗键坐标**：矩阵坐标一律以 `kle_v3_90key.json` → `editor.keyboard-tools.xyz` / `kbplacer` 为准。
- **别忘了 `Rev2.0`**：微雪屏 V1/V2 固件与 `GPIO3` 触摸中断不同。
- **别忘了先量实物再画板框**：官方图纸本身就有 `5.28` vs `5.18` 的 `0.10 mm` 标注差异。
