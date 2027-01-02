> **ZS99 NOVA 是 [frxncyyy/nova](https://github.com/frxncyyy/nova) 的独立社区移植，基于 [SodaPromise/nova-on-g100d](https://github.com/SodaPromise/nova-on-g100d) 的 G100D 移植工作，由 [aq86043](https://github.com/aq86043) 适配到 Panasonic LUMIX DC-ZS99 / DC2242 官方固件 V1.5。**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./logo-light.svg">
    <img alt="NOVA" src="./logo-light.svg" width="420">
  </picture>
</p>

<h3 align="center">为 Panasonic LUMIX DC-ZS99 带来胶片模拟、Live LUT、HDF、颗粒、水印、触屏与完整 NOVA 菜单</h3>

<p align="center">
  <img alt="Camera: DC-ZS99 / DC2242" src="https://img.shields.io/badge/camera-DC--ZS99%20%2F%20DC2242-FEB518?style=flat-square">
  <img alt="Firmware: V1.5" src="https://img.shields.io/badge/firmware-V1.5-555?style=flat-square">
  <img alt="Release: v1.1.1" src="https://img.shields.io/badge/release-v1.1.1-blue?style=flat-square">
  <img alt="Community project" src="https://img.shields.io/badge/status-community%20project-orange?style=flat-square">
</p>

<p align="center">
  <a href="#快速开始"><b>开始</b></a> ·
  <a href="#主要功能"><b>特色</b></a> ·
  <a href="./README_AI安装教程.md#5-纯原厂-zs99-v15-首次安装只做一次"><b>首次安装</b></a> ·
  <a href="#两条安装路线"><b>安装路线</b></a> ·
  <a href="#卡上-live-lut"><b>Live LUT</b></a> ·
  <a href="#界面截图"><b>界面截图</b></a> ·
  <a href="#常见问题"><b>求助</b></a> ·
  <a href="#ai-辅助安装"><b>给 AI 助手</b></a> ·
  <a href="https://github.com/aq86043/zs99-nova/releases/latest"><b>Releases</b></a>
</p>

---

**ZS99 NOVA v1.1.1** 是面向 Panasonic LUMIX DC-ZS99 V1.5 的完整社区增强包。它从 SD 卡加载到相机 RAM，不永久替换相机系统，带来完整 NOVA 菜单、HDF 高光扩散柔化、GX85 风格颗粒、9 款水印与拍摄参数、Leica / RICOH GR 胶片、品牌分类、收藏、4×3 立体胶卷列表、卡上 LUT 管理、触屏与 60 Hz 界面刷新。

> [!IMPORTANT]
> **仅支持 DC-ZS99 / DC2242 官方固件 Ver.1.5。** 已经装过 v1.0.0 / v1.1.0 或其他本项目 loader 的相机升级到 v1.1.1 **不需要重新刷 Flash**。v1.1.1 是 v1.1.0 的启动稳定性修复版：功能与 v1.1.0 相同，修复关机后拔出/重新插入 SD 卡时首次开机取景约 1 秒后黑屏的问题。纯原厂首次安装仍需两次 Flash 更新，存在变砖风险，请完整阅读 [AI 安装教程](./README_AI安装教程.md)。

## 界面截图

| 主页（已加载 Ektar 100） | HDF高光扩散柔化 |
|---|---|
| ![主页](./v11-home.png) | ![HDF高光扩散柔化](./v11-hdf-diffusion.png) |
| **微调：颗粒** | **微调：水印** |
| ![颗粒](./v11-finetune-grain.png) | ![水印](./v11-finetune-watermark-picker.png) |
| **卡上 LUT 设置** | **胶片 · 徕卡 · 列表** |
| ![卡上 LUT](./v11-card-lut.png) | ![徕卡列表](./v11-film-leica-list.png) |
| **胶片 · 徕卡 · 横排** | **胶片 · 理光GR · 列表** |
| ![徕卡横排](./v11-film-leica-horizontal.png) | ![理光列表](./v11-film-ricoh-list.png) |
| **胶片 · 理光GR · 横排** | |
| ![理光横排](./v11-film-ricoh-horizontal.png) | |

<a id="快速开始"></a>
## 快速开始

### 下载

- **完整 AI 安装/升级包（推荐）**：[ZS99_NOVA_AI_Install.zip](https://github.com/aq86043/zs99-nova/releases/latest/download/ZS99_NOVA_AI_Install.zip)
  - 约 **300.7 MiB**，包含预签名 `key / loader / restore` 安装包、四个最终卡文件、教程、AI 提示词、工具、公开公钥、校验脚本与截图。
  - **不含私钥。**
  - SHA-256：`817EBA6E3BD6B055005109978186431CF9F4A2B4C5312EF6CE3FAF80457B2A86`
- **单独卡文件**：[Z99LDR.BIN](https://github.com/aq86043/zs99-nova/releases/latest/download/Z99LDR.BIN) · [NOVALUTS.BIN](https://github.com/aq86043/zs99-nova/releases/latest/download/NOVALUTS.BIN) · [NOVAFILM.BIN](https://github.com/aq86043/zs99-nova/releases/latest/download/NOVAFILM.BIN) · [NOVAWM.BIN](https://github.com/aq86043/zs99-nova/releases/latest/download/NOVAWM.BIN)
- **安装/升级教程**：[README_AI安装教程.md](./README_AI安装教程.md) · [AI_PROMPT.txt](./AI_PROMPT.txt)
- **公开公钥**：[project_public_key.json](./project_public_key.json)
- **全部版本**：[Releases](https://github.com/aq86043/zs99-nova/releases)

<a id="两条安装路线"></a>
## 两条安装路线

### 路线 A：已装过本项目，NOVA 能打开（v1.0.0 / v1.1.0 → v1.1.1）

**不要重新刷 Flash。** AI 会先请用户把 SD 卡插入电脑并确认实际盘符，确认 `DCIM` 存在，并读取卡根 `Z99LDR.BIN` 的 SHA-256 判断版本：

- **已经是 v1.1.1**：SHA-256 为 `CBF5A80A...`，无需更新。
- **当前是 v1.1.0**：SHA-256 为 `08011B34...`。v1.1.1 只修主程序，AI 先把旧文件备份到 `NOVA 1.1.0版本备份文件 可自行删除`（若目录已存在先询问），然后只替换 `payload\Z99LDR.BIN`；`NOVALUTS.BIN`、`NOVAFILM.BIN`、`NOVAWM.BIN` 保持不变并核对哈希。
- **当前是 v1.0.0 或更早**：AI 先备份到 `NOVA 1.0版本备份文件 可自行删除`，按需补齐 `payload\LUTS` 模板目录，保留已有 `LUTS` 和全部用户 LUT，然后用 v1.1.1 `payload` 的四个文件覆盖卡根：`Z99LDR.BIN`、`NOVALUTS.BIN`、`NOVAFILM.BIN`、`NOVAWM.BIN`。

保留 `DCIM`、`LUTS`、`NOVA.CFG`；确认卡根没有 `ZS99_V15.bin`。安全弹出后，扣电池 + 拔卡冷复位 15–20 秒，再插卡开机。进入取景后长按 DISP 约 0.6–1 秒即可进入 NOVA v1.1.1。升级后首次启动请等约 5–8 秒让延迟恢复完成。

四个文件的 SHA-256 必须逐一核对，见下方“最终卡文件校验”。缺少 `NOVAWM.BIN` 会导致水印提示缺少数据包；缺少 `NOVAFILM.BIN` 会影响 Leica / RICOH GR 等扩展胶片；缺少 `NOVALUTS.BIN` 会影响彩色胶片与内置 LUT。

### 路线 B：纯原厂 ZS99 V1.5，需要首次安装

纯原厂相机需要由官方更新器写两次 Flash：

1. `key` 0x0153：让相机持久信任项目公钥；
2. `loader` 0x0154：写入 288 B Stage-1，开机时从 SD 卡读取 `Z99LDR.BIN`。

随后再把 `payload` 中四个卡文件放入 SD 卡根。完整命令、预期输出、风险和检查项都在 [README_AI安装教程.md](./README_AI安装教程.md)。

> [!WARNING]
> 首次 Flash 更新中断电、拔电池或接触不良可能导致相机无法开机，目前没有独立救砖工具。请充满电池、备份照片，并让 AI 严格按教程一次只执行一步。所有 `--write` / `--send` 命令必须得到用户明确确认。

<a id="ai-辅助安装"></a>
## AI 辅助安装

本仓库专门为“用户 + AI 助手”准备了可执行手册。把 `AI_PROMPT.txt` 的内容直接交给 AI 即可。

1. 下载并解压 `ZS99_NOVA_AI_Install.zip`。
2. 让 AI 先运行 `verify_release.ps1`，确认 **43 个文件** SHA-256 全部通过。
3. AI 先判断路线：
   - **已有 NOVA / loader**：先插卡询问盘符并确认 `DCIM`，按 `Z99LDR.BIN` 哈希判断当前版本：v1.1.0 只替换 `Z99LDR.BIN`；v1.0.0 或更早先备份再复制四个 `payload` 卡文件；已是 v1.1.1 则停止。**绝不运行 `--write` 或 `--send`**；
   - **纯原厂 V1.5**：按教程执行 `key`、`loader` 两次 Flash，再复制四个卡文件。
4. AI 执行复制、`--write` 或 `--send` 前，必须说明目的、完整命令、预期输出和失败处理，并等待用户明确回复“确认执行”。
5. 相机上的升级确认、按键操作由用户完成；任何哈希不符、USB 设备不是 `04DA:2370` 或现象不符，AI 必须立即停止。

<a id="主要功能"></a>
## 主要功能（v1.1.1）

### HDF 高光扩散柔化

- 微调 → 光效 → `HDF 高光扩散柔化（照片）`，Off / 弱 / 标准 / 强。
- 主界面按物理 **FN2** 可直接弹出 HDF 状态气泡；胶片横排、列表页的 HDF 按钮也使用同一气泡和标题。
- 采用 GX85 NOVA 的 4×4 高光提取、32×14 网格、双次 [1,2,1]/4 高斯扩散与 Y 平面 screen 混合。

### 颗粒系统

- 黑白银盐颗粒：GX85 同源 3×3 核与亮度响应。
- 彩色颗粒：青 / 品红 / 黄染料云，需开启颗粒。
- 正片 / 负片幅度曲线、细 / 中 / 粗颗粒尺寸。
- 仅处理照片 JPEG；连拍照片需关闭。

### 水印与拍摄参数

- 9 款水印：LUMIX 叠加、2027 新年、LUMIX 星星、极简白框、暗黑边框、右下角标、胶片日期、松下叠加2、松下叠加1。
- 支持真实重力方向、4:3 / 3:2 / 16:9 / 1:1 画幅、自动挡快门/ISO/等效焦距参数开关。
- 松下 LOGO 蓝色与黑色版本、阴影层、窄白/暗边框与照片外白边。
- 需要卡根 `NOVAWM.BIN`。
### 胶片库与品牌分类

- 完整 NOVA 胶片库、LUMIX 14 个真实格调、Leica 20 款、RICOH GR 3 款及其他扩展胶片。
- **FN3**：类型分类 ↔ 品牌分类（收藏、徕卡、理光GR、柯达、富士、伊尔福等）。
- **FN2**：收藏 / 取消收藏，收藏页排在首位，其他分类显示实心星标。
- **FN1**：横排立体胶卷罐 ↔ 4×3 列表网格；再次进入自动定位当前已加载胶片。
- 已加载胶片再次确认即可卸载；任意胶片确认后再确认也可卸载。

### Live LUT 与卡上 LUT

- 内置 328 条：326 条 `NOVALUTS.BIN` + 2 条 V-Log。
- 卡上 LUT 采用 GX85 风格管理，最多 **80 槽位**。
- `LUTS\*.CUB` 支持 8.3 文件名，`.cube` 只需改扩展名即可；可选 `LUTS\NAMES.TXT` 显示中文别名。
- 卡上 LUT 设置中提供：LUT 计数、输入基底切换、载入卡上 LUT（进度页实时更新）、卸载卡上 LUT、格式与 NAMES.TXT 说明。
- 载入时可把前 16 个空闲导入槽转为 `LUTnn.GX3`（成功后删除源 `.CUB`），多余 `.CUB` 保留并生成 `.GXC` 缓存。

### 界面、稳定性与性能

- 60 Hz dirty-row LCD 刷新，触屏完整可用；菜单关闭时触摸透传原厂。
- 主界面 2×2 卡片、微调页分组重排、HDF / 颗粒 / 水印说明气泡。
- 界面设置（语言、主题色、呼出键、状态栏、触控、透明度等）持久化到 `NOVA.CFG / NOVA.NEW`。
- 按最后输入时间续期原厂息屏定时器；半按快门退出 NOVA 并恢复原厂对焦。
- v1.1.1 修复关机后拔出/重新插入 SD 卡时，首次开机取景约 1 秒后黑屏的问题；同时保留 v1.1.0 对卡上 LUT 导入进度、输入基底切换、HDF/颗粒/水印叠拍与 JPEG+RAW 连拍花屏的修复。

<a id="卡上-live-lut"></a>
## 卡上 Live LUT

1. 卡根新建 `LUTS` 文件夹。
2. 放入标准 3D `.cube` 文本 LUT，扩展名改成 `.CUB`。
3. 文件名使用 8.3：点前最多 8 个英文字母/数字，例如 `PORTRA4.CUB`；总数不超过 80。
4. 可选新建 UTF-8 `LUTS\NAMES.TXT`，每行 `PORTRA4=柯达波特拉`。
5. 进入 NOVA → 实时LUT → 卡上 LUT 设置 → 载入卡上 LUT。

> [!CAUTION]
> “载入卡上 LUT”成功转换为 `LUTnn.GX3` 后会删除源 `.CUB`。操作前请先备份整个 `LUTS` 文件夹。

<a id="最终卡文件校验"></a>
## 最终卡文件校验

| 文件 | 大小 | SHA-256 |
|---|---:|---|
| `Z99LDR.BIN` | 524,128 B | `CBF5A80A72F4EBA2D2884ABABA13BDE02C0E1CEC430D548FEB649E0CFFD3DEC4` |
| `NOVALUTS.BIN` | 721,120 B | `BD14ACF9EEC5BE24B6E6BA1F49C0D7B253EA66FE0B229AA640FE01D9875343A8` |
| `NOVAFILM.BIN` | 52,504 B | `56D02F11639FDF6D43AC219C5933CBA11D8590F637451066C42CF447B5B0D7DB` |
| `NOVAWM.BIN` | 38,016 B | `3FB0566F38FF8D00D37DA24B25AEC387E2319E88C87D9B6E5C397ECA874C3E04` |
<a id="常见问题"></a>
## 常见问题

- **升级需要重新刷 key / loader 吗？** 不需要。已有本项目 loader 时只复制四个 payload 文件。
- **水印提示缺少 NOVAWM.BIN？** 卡根缺少 `NOVAWM.BIN`，复制并核对哈希。
- **徕卡 / 理光胶片缺失？** 卡根缺少 `NOVAFILM.BIN`，复制并核对哈希。
- **卡上 LUT 不显示？** 确认目录是 `LUTS`、扩展名是 `.CUB`、文件名符合 8.3、总数不超过 80，重启 NOVA 再试。
- **连拍花屏？** 连拍照片请关闭 HDF、颗粒、水印与参数；v1.1.1 已修复全关时 JPEG 钩子残留和重叠处理冲突。
- **设置重启后恢复默认？** 退出 NOVA 后等 1–2 秒再关机或断电。
- **开机没 NOVA？** 核对四个卡文件哈希；扣电池 + 拔卡 15–20 秒冷复位；长按 DISP 约 0.6–1 秒。若仍无效，移走 `Z99LDR.BIN` 可安全回退原厂。

<a id="安全说明"></a>
## 安全说明

- 本仓库与发布包不包含项目私钥；只使用已签名的预构建安装包，不要重新签名。
- 纯原厂首次安装存在变砖风险，且没有独立救砖工具；不满足机型、固件、电池、备份条件时不要执行。
- 安装前先运行 `verify_release.ps1`；任何哈希不符都停止。
- 不要把本仓库文件与其他机型或其他 ZS99 固件版本的包混用。
- 本项目为个人研究/社区分享，与 Panasonic 无关联，不提供任何明示或暗示的担保；刷机与使用风险由用户自行承担。

<a id="致谢与来源"></a>
## 移植关系与致谢

| 层级 | 项目 | 贡献 |
|---|---|---|
| 上游 NOVA | [frxncyyy/nova](https://github.com/frxncyyy/nova) | NOVA 菜单、胶片库、Live LUT 与基础工具链 |
| G100D 移植参考 | [SodaPromise/nova-on-g100d](https://github.com/SodaPromise/nova-on-g100d) | 同代 Lumix 平台的移植组织与显示/触屏参考 |
| GX85 功能参考 | [zxy-10/lumix-gx85-by-xhs-amobai](https://github.com/zxy-10/lumix-gx85-by-xhs-amobai) | 颗粒/彩色颗粒/曲线/Halation、卡上 LUT 管理与导入流程参考 |
| ZS99 / DC2242 移植 | [aq86043/zs99-nova](https://github.com/aq86043/zs99-nova) | ZS99 平台层、显示/按键/触屏/图像钩子、HDF、水印、胶片扩展、品牌分类、中文文档与 AI 安装流程 |