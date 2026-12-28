> **ZS99 NOVA 是 [frxncyyy/nova](https://github.com/frxncyyy/nova) 的独立社区移植，基于 [SodaPromise/nova-on-g100d](https://github.com/SodaPromise/nova-on-g100d) 的 G100D 移植工作，由 [aq86043](https://github.com/aq86043) 适配到 Panasonic LUMIX DC-ZS99 / DC2242 官方固件 V1.5。**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./logo-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./logo-light.svg">
    <img alt="NOVA" src="./logo-light.svg" width="420">
  </picture>
</p>

<h3 align="center">为 Panasonic LUMIX DC-ZS99 带来胶片模拟、Live LUT、触屏与完整 NOVA 菜单</h3>

<p align="center">
  <img alt="Camera: DC-ZS99 / DC2242" src="https://img.shields.io/badge/camera-DC--ZS99%20%2F%20DC2242-FEB518?style=flat-square">
  <img alt="Firmware: V1.5" src="https://img.shields.io/badge/firmware-V1.5-555?style=flat-square">
  <img alt="Release: v1.0.0" src="https://img.shields.io/badge/release-v1.0.0-blue?style=flat-square">
  <img alt="Community project" src="https://img.shields.io/badge/status-community%20project-orange?style=flat-square">
</p>

<p align="center">
  <a href="#快速开始"><b>开始</b></a> ·
  <a href="#主要功能"><b>特色</b></a> ·
  <a href="./README_AI安装教程.md#5-纯原厂-zs99-v15-首次安装只做一次"><b>首次安装</b></a> ·
  <a href="#两条安装路线"><b>安装路线</b></a> ·
  <a href="./README_AI安装教程.md#6-可选在-sd-卡增加自己的-live-lut"><b>Live LUT</b></a> ·
  <a href="#界面截图"><b>界面截图</b></a> ·
  <a href="./README_AI安装教程.md#10-常见问题"><b>求助</b></a> ·
  <a href="#ai-辅助安装"><b>给 AI 助手</b></a> ·
  <a href="https://github.com/aq86043/zs99-nova/releases/latest"><b>Releases</b></a>
</p>

---

**ZS99 NOVA 是一个面向 Panasonic LUMIX DC-ZS99 V1.5 的独立社区增强项目。** 它从 SD 卡加载到相机内存，为 ZS99 带来完整 NOVA 菜单、胶片库、Live LUT、触屏、4×3 立体胶卷网格、微调、界面设置，以及真实 RTC 时间和电池状态。

NOVA 主体每次开机从 SD 卡读取，不永久替换相机系统。只有纯原厂首次安装时，才由相机自身更新器写入一次项目公钥和 Stage-1 SD 加载器；之后升级 NOVA 只需替换卡根 `Z99LDR.BIN`。

> [!IMPORTANT]
> **仅支持 DC-ZS99 / DC2242 官方固件 Ver.1.5。** 纯原厂首次安装需要更新 Flash 两次（项目公钥包 + Stage-1 loader 包）；更新中断电或接触不良可能导致相机无法开机，目前没有独立救砖工具。开始前请充满电池、备份照片，并完整阅读 [AI 安装教程](./README_AI安装教程.md)。本发布包不包含项目私钥，只包含公开公钥和预签名安装包。

## 界面截图

| 主页（已加载 Ektar 100） | 微调 |
|---|---|
| ![主页——已加载 Ektar 100](./home-loaded.png) | ![微调](./fine-tune.png) |
| **胶片 4×3 网格** | **收藏胶卷架（实心星标）** |
| ![胶片网格](./film-grid.png) | ![收藏胶卷架](./film-shelf-favorite.png) |
| **LUMIX 格调（14 个真实胶片/风格）** | **Live LUT（内置 328 条）** |
| ![LUMIX 格调](./lumix-grid.png) | ![Live LUT](./live-lut-328.png) |
| **界面设置** | |
| ![界面设置](./interface-settings.png) | |

<a id="快速开始"></a>
## 快速开始

### 下载

- **完整发布包（推荐）**：[ZS99_NOVA_AI_Install.zip](https://github.com/aq86043/zs99-nova/releases/latest/download/ZS99_NOVA_AI_Install.zip)  
  约 300.7 MiB，包含预签名 `key/loader/restore` 安装包、最终卡文件、工具、公开公钥、校验脚本、AI 教程和截图；**不含私钥**。
- **单独卡文件**：[Z99LDR.BIN](https://github.com/aq86043/zs99-nova/releases/latest/download/Z99LDR.BIN) · [NOVALUTS.BIN](https://github.com/aq86043/zs99-nova/releases/latest/download/NOVALUTS.BIN)
- **安装教程**：[README_AI安装教程.md](./README_AI安装教程.md) · [AI_PROMPT.txt](./AI_PROMPT.txt)
- **公开公钥**：[project_public_key.json](./project_public_key.json)
- **全部版本**：[Releases](https://github.com/aq86043/zs99-nova/releases)

发布 ZIP SHA-256：`E05484780E002EDEC8972F2591B66F9B04F2408D5CE6A73A05CA73A2D637189D`

## 移植关系与来源

| 层级 | 项目 | 贡献 |
|---|---|---|
| 上游 NOVA | [frxncyyy/nova](https://github.com/frxncyyy/nova) | NOVA 菜单与界面核心、胶片库、Live LUT、图像引擎和基础工具链 |
| G100D 移植参考 | [SodaPromise/nova-on-g100d](https://github.com/SodaPromise/nova-on-g100d) | 同代 Lumix 平台的移植组织、首次安装/恢复思路、显示/触屏/胶片功能适配参考 |
| ZS99 / DC2242 移植 | [aq86043/zs99-nova](https://github.com/aq86043/zs99-nova) | ZS99 专用平台层、显示/按键/触屏/图像钩子、SD 加载器与签名更新包、胶片/LUT/网格/收藏/微调/界面设置适配、中文文档与 AI 安装流程 |

ZS99 NOVA 是独立社区研究项目，与 Panasonic 无关联，也未获 Panasonic、Kodak、Fujifilm 或其他商标所有者的认可或赞助。上游 NOVA、G100D 移植及第三方资源的版权和许可见各自仓库。

## 两条安装路线

1. **已装过本项目 loader**：无需再刷 Flash。把发布包里的 `payload/Z99LDR.BIN` 和 `payload/NOVALUTS.BIN` 复制到 SD 卡根目录，冷复位后长按 DISP 约 0.6–1 秒进入 NOVA。
2. **纯原厂 ZS99 V1.5**：按教程依次完成：
   - `key` 0x0153：在服务模式 `04DA:2370` 临时替换 RAM 公钥，让相机写入并持久信任项目公钥；
   - `loader` 0x0154：写入 288 B Stage-1，使开机时从 SD 卡加载 `Z99LDR.BIN`；
   - 放入最终卡文件并冷复位。

完整卸载请使用教程中的 `restore` 0x0155 预签名恢复包。

<a id="ai-辅助安装"></a>
## AI 辅助安装

本仓库专门为“用户 + AI 助手”准备了完整安装手册：

1. 下载 `ZS99_NOVA_AI_Install.zip` 并解压；
2. 让 AI 先运行 `verify_release.ps1` 校验全部文件；
3. 把 [AI_PROMPT.txt](./AI_PROMPT.txt) 的内容交给 AI；
4. AI 只负责校验、准备 SD 卡、执行命令和检查结果；相机上的按键、升级确认必须由用户完成；
5. 未得到用户明确确认前，不允许执行任何 `--write` 或 `--send`；异常时立即停止。

## 主要功能

- 完整 NOVA 全屏菜单、触屏、60 Hz 流畅刷新
- 胶片库、收藏（Fn2 实心星标）、最近使用、4×3 原版立体胶卷网格（Fn1）
- LUMIX 格调 14 个真实胶片/风格；已加载胶片再次确认即卸载
- Live LUT：`NOVALUTS.BIN` 326 条 + 2 条内建 V-Log，共 **328 条**；另支持 SD 卡 `LUTS\LUT01.CUB` … `LUT12.CUB`
- 卡上 LUT 输入基底原位切换（V-Log L / Camera style），不会退出 NOVA
- 微调页面：胶片强度、扫描版本、胶片白平衡、冷暖/色调等
- 界面设置：语言、主题强调色、呼出快捷键、取景器状态标签等，配置保存到 `NOVA.CFG` / `NOVA.NEW`
- 顶部真实时间与电池百分比；右上角眼睛为 Peek 预览按钮

## 最终卡文件校验

| 文件 | 大小 | SHA-256 |
|---|---:|---|
| `Z99LDR.BIN` | 496,232 B | `F163DD6BEC7C332155AEEEACA0F30510F761548AE510890FE361DA2F5DF32AA6` |
| `NOVALUTS.BIN` | 721,120 B | `BD14ACF9EEC5BE24B6E6BA1F49C0D7B253EA66FE0B229AA640FE01D9875343A8` |

## 安全说明

- 本仓库与发布包不包含项目私钥；安装只使用已经签名的预构建包，不需要重新签名。
- 首次 Flash 安装存在变砖风险且无独立救砖办法；不满足机型、固件、电池、备份条件时请勿安装。
- 安装前先运行发布包内的 `verify_release.ps1` 校验全部文件。
- 不要把本仓库的 `Z99LDR.BIN` 与其他机型或其他 ZS99 固件版本的包混用。

## 致谢与声明

- **NOVA 上游**：[frxncyyy/nova](https://github.com/frxncyyy/nova) 及贡献者
- **G100D 移植**：[SodaPromise/nova-on-g100d](https://github.com/SodaPromise/nova-on-g100d)
- **NOVA 字样 Logo**：沿用上游 NOVA / G100D 移植仓库的 NOVA wordmark
- **ZS99 / DC2242 移植与文档**：aq86043
- 本项目为个人研究/社区分享，与 Panasonic 无关联，不提供任何明示或暗示的担保；刷机与使用风险由使用者自行承担。
