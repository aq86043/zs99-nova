# ZS99 NOVA（DC-ZS99 V1.5）

适用于 **Panasonic LUMIX DC-ZS99 / DC2242，官方固件 Ver.1.5** 的 NOVA 完整菜单移植。项目为个人/社区研究，与 Panasonic 无关联。

> [!WARNING]
> **仅支持 DC-ZS99 官方 V1.5。** 纯原厂相机首次安装需要更新 Flash 两次（项目公钥包 + Stage-1 loader 包）；更新中断电或接触不良可能导致相机无法开机，目前没有独立救砖工具。开始前请充满电池、备份照片，并完整阅读教程。运行 NOVA 后不再写 Flash/EEPROM，以后只需替换 SD 卡根目录的 `Z99LDR.BIN`。

## 界面截图

| 主页（已加载 Ektar 100） | 微调 |
|---|---|
| ![主页——已加载 Ektar 100](./home.png) | ![微调](./fine-tune.png) |
| **胶片 4×3 网格** | **收藏胶卷架（实心星标）** |
| ![胶片网格](./film-grid.png) | ![收藏胶卷架](./film-shelf-favorite.png) |
| **LUMIX 格调（14 个真实胶片/风格）** | **Live LUT（内置 328 条）** |
| ![LUMIX 格调](./lumix-grid.png) | ![Live LUT](./live-lut.png) |
| **界面设置** | |
| ![界面设置](./interface-settings.png) | |

## 下载与 AI 辅助安装

- **完整发布包（推荐）**：[Releases](https://github.com/aq86043/zs99-nova/releases/latest) 中的 `ZS99_NOVA_AI_Install.zip`（包含预签名安装包、最终卡文件、工具、公开公钥、校验脚本和教程；**不含私钥**）
- **AI 安装教程**：[README_AI安装教程.md](./README_AI安装教程.md)
- **复制给 AI 的提示词**：[AI_PROMPT.txt](./AI_PROMPT.txt)
- **公开公钥**：[project_public_key.json](./project_public_key.json)

发布 ZIP SHA-256：`E05484780E002EDEC8972F2591B66F9B04F2408D5CE6A73A05CA73A2D637189D`

## 两条路线

1. **已装过本项目 loader**：无需再刷 Flash。把发布包里的 `payload/Z99LDR.BIN` 和 `payload/NOVALUTS.BIN` 复制到 SD 卡根目录，冷复位后长按 DISP 约 0.6–1 秒进入 NOVA。
2. **纯原厂 ZS99 V1.5**：按教程依次完成：
   - `key` 0x0153：在服务模式 `04DA:2370` 临时替换 RAM 公钥，让相机写入并持久信任项目公钥；
   - `loader` 0x0154：写入 288 B Stage-1，使开机时从 SD 卡加载 `Z99LDR.BIN`；
   - 放入最终卡文件并冷复位。

完整卸载请使用教程中的 `restore` 0x0155 预签名恢复包。

## 主要功能

- 完整 NOVA 全屏菜单、触屏、60 Hz 流畅刷新
- 胶片库、收藏（Fn2 实心星标）、最近使用、4×3 原版立体胶卷网格（Fn1）
- LUMIX 格调 14 个真实胶片/风格；已加载胶片再次确认即卸载
- Live LUT：内置/包 LUT 与 SD 卡 `LUTS\LUT01.CUB` … `LUT12.CUB`
- 卡上 LUT 输入基底原位切换（V-Log L / Camera style），不会退出 NOVA
- 顶部真实时间与电池百分比；右上角眼睛为 Peek 预览按钮
- 界面设置、胶片、收藏、LUT 状态由 `NOVA.CFG` / `NOVA.NEW` 保存

## 最终卡文件校验

| 文件 | 大小 | SHA-256 |
|---|---:|---|
| `Z99LDR.BIN` | 496,232 B | `F163DD6BEC7C332155AEEEACA0F30510F761548AE510890FE361DA2F5DF32AA6` |
| `NOVALUTS.BIN` | 721,120 B | `BD14ACF9EEC5BE24B6E6BA1F49C0D7B253EA66FE0B229AA640FE01D9875343A8` |

## 安全说明

- 本仓库与发布包不包含项目私钥；安装只使用已经签名的预构建包，不需要重新签名。
- 首次 Flash 安装存在变砖风险且无独立救砖办法；不满足机型、固件、电池、备份条件时请勿安装。
- 安装前先运行发布包内的 `verify_release.ps1` 校验全部文件。

## 致谢

- NOVA upstream：`frxncyyy`
- G100D 移植参考：`SodaPromise/nova-on-g100d`
- ZS99 / DC2242 移植与适配：`aq86043`
