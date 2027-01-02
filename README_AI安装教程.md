# Panasonic DC-ZS99 NOVA v1.1.1 安装教程（AI 辅助执行版）

> 适用机型：**Panasonic LUMIX DC-ZS99 / TZ99 同系 DC2242，官方固件 Ver.1.5**。当前发布版：**v1.1.1**。  
> 本教程面向“用户 + AI 助手”共同安装：用户负责在相机上按键、确认升级和判断屏幕提示；AI 负责校验文件、准备 SD 卡、执行命令、检查输出并在异常时立即停下。  
> 本发布包是个人/社区研究项目，与 Panasonic 无关，风险自担。

> **v1.1.1 是 v1.1.0 的启动稳定性修复版。** 功能与 v1.1.0 相同，修复关机后拔出/重新插入 SD 卡时，首次开机取景约 1 秒后黑屏的问题。已经安装 v1.1.0 的用户不需要重刷 Flash，只需替换卡根 `Z99LDR.BIN`；v1.0.0 或更早用户按路线 A 备份后更新卡文件。

## 0. 先读：风险与硬性限制

1. **只支持 ZS99 / DC2242 官方 V1.5。** 不要用于其他型号，也不要用于其他固件版本。安装包中的地址、签名基准和版本门控均绑定 V1.5。
2. **纯原厂相机首次安装需要写两次机身 Flash**：
   - 第 1 次写 `key` 包：让相机改为信任本项目的签名公钥；
   - 第 2 次写 `loader` 包：加入 288 B 的 Stage-1，开机时从 SD 卡根读取 `Z99LDR.BIN`。
3. **写 Flash 时断电、拔电池、拔卡或 USB/读卡器接触不良，可能导致相机无法开机。目前没有独立救砖工具。** `restore` 包也要求相机仍能开机并进入官方更新提示才能使用。
4. 开始前必须：电池充满、备份全部照片、使用可靠数据线和相机格式化过的 SD 卡、全程不要碰相机或线缆。
5. **运行 NOVA 后不写 Flash/EEPROM。** 以后升级 NOVA 只需要替换 SD 卡根目录的四个卡文件：`Z99LDR.BIN`、`NOVALUTS.BIN`、`NOVAFILM.BIN`、`NOVAWM.BIN`，不需要再次刷机。
6. 本发布包**不包含项目私钥**，只包含公开公钥和已经签好名的安装包。不要尝试重新构建、重新签名或向他人索取 `keys\zs99_project_p256.json`。
7. 若相机不是 V1.5、无法进入 `04DA:2370`、电池未满、重要照片未备份，或者用户对步骤有任何犹豫：**立即停止，不要写 Flash**。

---

## 1. 发布包目录

```text
ZS99_NOVA_AI_Install\
├─ README_AI安装教程.md          ← 本文件
├─ AI_PROMPT.txt                 ← 可直接复制给 AI 的提示词
├─ project_public_key.json       ← 项目公钥（公开，不是私钥）
├─ verify_release.ps1            ← 发布文件完整性校验
├─ SHA256SUMS.txt                ← 所有发布文件的 SHA-256
├─ payload\                      ← 最终 SD 卡运行文件（升级时四个都要复制）
│  ├─ Z99LDR.BIN                 ← NOVA 主体（524,128 B）
│  ├─ NOVALUTS.BIN               ← 彩色胶片/内置 LUT 数据包（721,120 B）
│  ├─ NOVAFILM.BIN               ← 徕卡/理光及扩展相机格调胶片表（52,504 B）
│  ├─ NOVAWM.BIN                 ← 水印字体与图案数据包（38,016 B）
│  └─ LUTS\                      ← 可选：卡上 LUT（.CUB）与 NAMES.TXT 显示别名
├─ zs99_tools\                   ← SD 准备、服务模式探测、发布后只读诊断脚本
├─ vendor\                       ← 脚本所需 Python 库（PyUSB/libusb，仅公开依赖）
└─ work\
   ├─ official_v15_plain\03_program.bin   ← 公钥探针校验用的官方 V1.5 明文 program
   └─ packages\
      ├─ manifest.json
      ├─ key\ZS99_V15.bin       ← 0x0153：替换信任公钥
      ├─ loader\ZS99_V15.bin    ← 0x0154：加入 Stage-1 SD 加载器
      └─ restore\ZS99_V15.bin   ← 0x0155：完整恢复原厂 V1.5（含原厂公钥、去 loader）
```

三个 `ZS99_V15.bin` 都约 105.8 MB，且**在 SD 卡根目录里必须叫 `ZS99_V15.bin`**；脚本会从对应 `work\packages\<step>\` 自动复制并改名。

---

## 2. 用户先确认的 5 件事

开始前，请用户亲自确认：

- [ ] 相机型号是 **DC-ZS99**，不是其他 Lumix。
- [ ] 相机菜单 `Version Disp` 显示 **Ver.1.5**。
- [ ] 电池已充满（最好充到指示灯灭）。
- [ ] 重要照片/视频已经备份。
- [ ] 有一张**在相机里格式化过**的 SD 卡（卡根有 `DCIM` 文件夹）、读卡器、可靠 USB 数据线，以及 Windows 电脑。

任何一项不满足，都不要执行本教程的 Flash 安装。

---

## 3. Windows 环境

需要：

- Windows 10/11 64 位；
- 64 位 Python 3.10 或更高版本（安装时勾选 Add Python to PATH）；
- 管理员权限 PowerShell（仅用于安装 WinUSB 驱动和访问 USB）；
- 首次进入服务模式时，用官方 Zadig 给 `04DA:2370` 绑定一次 WinUSB 驱动：<https://zadig.akeo.ie/>。

打开 PowerShell，进入本发布包目录并检查环境：

```powershell
Set-Location "C:\把你的路径\ZS99_NOVA_AI_Install"
python --version
python -c "import struct; print(struct.calcsize('P')); assert struct.calcsize('P') == 8"
.\verify_release.ps1
```

预期：Python 为 64 位，`verify_release.ps1` 最后打印 `PASS: ... release files verified`。若哈希不匹配，**整包重新下载/复制，不要继续**。

---

## 4. 两条路线：先判断相机是否装过本项目的 loader

### 路线 A：相机已装过本项目，NOVA 能打开（v1.0.0 / v1.1.0 → v1.1.1）

如果这台相机以前已经安装过 ZS99 NOVA，升级 v1.1.1 **不需要重新刷 Flash，也不要运行 key / loader 更新**。v1.1.1 只修复启动时序，功能与 v1.1.0 相同。

1. AI 先请用户把 SD 卡插入读卡器并接到电脑，然后询问实际盘符（下文以 `E:\` 为例，绝对不能自己猜盘符）。得到盘符后只读确认：
   - 该盘是可移动卷且不是系统盘；
   - 卡根存在 `DCIM`；
   - 读取卡根现有 `Z99LDR.BIN` 的大小和 SHA-256，用它判断当前版本：
     - **v1.1.1**：524,128 B，`CBF5A80A72F4EBA2D2884ABABA13BDE02C0E1CEC430D548FEB649E0CFFD3DEC4`；
     - **v1.1.0**：524,096 B，`08011B34012B45D9DCE370910065659173F91BAF1EBB5D469DF6CEA1756BA8D4`；
     - **v1.0.0**：496,232 B，`F163DD6BEC7C332155AEEEACA0F30510F761548AE510890FE361DA2F5DF32AA6`。

2. **若已经是 v1.1.1**：说明无需更新，停止，不要覆盖任何文件。

3. **若当前是 v1.1.0 → v1.1.1（只替换主程序）**：
   - 在卡根新建备份目录 `NOVA 1.1.0版本备份文件 可自行删除`。若该目录已存在，不能静默覆盖，先询问用户是否保留旧备份或改用新目录名。
   - 把卡根现有 `Z99LDR.BIN`、`NOVALUTS.BIN`、`NOVAFILM.BIN`、`NOVAWM.BIN`、`NOVA.CFG`、`NOVA.NEW` 复制到该备份目录；不存在的文件跳过。
   - 备份完成后只覆盖一个新的主程序：

```powershell
$sd = 'E:\'  # 必须替换为用户确认的盘符
$backup = Join-Path $sd 'NOVA 1.1.0版本备份文件 可自行删除'
New-Item -ItemType Directory -Force -Path $backup | Out-Null
foreach ($n in 'Z99LDR.BIN','NOVALUTS.BIN','NOVAFILM.BIN','NOVAWM.BIN','NOVA.CFG','NOVA.NEW') {
    $src = Join-Path $sd $n
    if (Test-Path -LiteralPath $src) { Copy-Item -LiteralPath $src -Destination (Join-Path $backup $n) -Force }
}
Copy-Item .\payload\Z99LDR.BIN (Join-Path $sd 'Z99LDR.BIN') -Force
```

   - `NOVALUTS.BIN`、`NOVAFILM.BIN`、`NOVAWM.BIN` 保持不动；核对它们仍与下面的固定哈希一致，不要删除 `DCIM`、`LUTS`、`NOVA.CFG`、`NOVA.NEW`。

4. **若当前是 v1.0.0 或其他旧 NOVA（更新完整卡文件）**：
   - 在卡根新建备份目录 `NOVA 1.0版本备份文件 可自行删除`。若同名目录已存在，先询问用户，不能直接覆盖已有备份。
   - 备份卡根现有 `Z99LDR.BIN`、`NOVALUTS.BIN`、`NOVAFILM.BIN`、`NOVAWM.BIN`、`NOVA.CFG`、`NOVA.NEW`；不存在的文件跳过。
   - 如果卡根没有 `LUTS`，把发布包的 `payload\LUTS`（含放入 LUT 的说明 TXT）复制到卡根；如果已有 `LUTS`，保留用户的 `.CUB`、`.GXC`、`NAMES.TXT`，绝不删除或覆盖。
   - 备份完成后，把 v1.1.1 发布包 `payload` 内的四个运行文件覆盖到卡根：

```powershell
Copy-Item .\payload\Z99LDR.BIN    (Join-Path $sd 'Z99LDR.BIN')    -Force
Copy-Item .\payload\NOVALUTS.BIN  (Join-Path $sd 'NOVALUTS.BIN')  -Force
Copy-Item .\payload\NOVAFILM.BIN  (Join-Path $sd 'NOVAFILM.BIN')  -Force
Copy-Item .\payload\NOVAWM.BIN    (Join-Path $sd 'NOVAWM.BIN')    -Force
```

5. 核对卡根四个文件的大小与 SHA-256：

```powershell
Get-FileHash (Join-Path $sd 'Z99LDR.BIN')   -Algorithm SHA256
Get-FileHash (Join-Path $sd 'NOVALUTS.BIN') -Algorithm SHA256
Get-FileHash (Join-Path $sd 'NOVAFILM.BIN') -Algorithm SHA256
Get-FileHash (Join-Path $sd 'NOVAWM.BIN')   -Algorithm SHA256
```

应为：

- `Z99LDR.BIN`：`CBF5A80A72F4EBA2D2884ABABA13BDE02C0E1CEC430D548FEB649E0CFFD3DEC4`（524,128 B）
- `NOVALUTS.BIN`：`BD14ACF9EEC5BE24B6E6BA1F49C0D7B253EA66FE0B229AA640FE01D9875343A8`（721,120 B）
- `NOVAFILM.BIN`：`56D02F11639FDF6D43AC219C5933CBA11D8590F637451066C42CF447B5B0D7DB`（52,504 B）
- `NOVAWM.BIN`：`3FB0566F38FF8D00D37DA24B25AEC387E2319E88C87D9B6E5C397ECA874C3E04`（38,016 B）

6. 安全弹出 SD 卡并装回相机。升级后首次启动请等约 5–8 秒让原厂启动和 NOVA 延迟恢复完成；正常取景后长按 DISP 约 0.6–1 秒，应能进入 NOVA v1.1.1 主界面并进入胶片/微调。

> v1.1.1 专门修复“关机 → 拔出 SD 卡 → 插回 → 首次开机约 1 秒后黑屏”的时序问题：NOVA 现在会等原厂启动稳定 3 秒后再安装相机钩子。v1.1.0 用户只需替换 `Z99LDR.BIN`；v1.0.0 用户仍复制四个文件。
### 路线 B：纯原厂 ZS99 V1.5，或复制文件后长按 DISP 仍没有 NOVA

说明相机 Flash 还没有项目 loader，需要按第 5 节完整执行一次首次安装。**如果是纯原厂机，不要先往卡里放 `Z99LDR.BIN`；先按第 5 节准备安装卡。**

---

## 5. 纯原厂 ZS99 V1.5 首次安装（只做一次）

> 原则：一次只做一步。每完成一次 Flash 更新，先确认相机能正常开机、拍照、回放，再做下一步。

### 5.1 准备一张干净的安装 SD 卡

1. 备份卡内所有内容。
2. 在 ZS99 里执行一次格式化。
3. 卡插电脑，确认卡根存在 `DCIM` 文件夹。
4. 卡根不要放 `Z99LDR.BIN`、`NOVALUTS.BIN`、`NOVAFILM.BIN`、`NOVAWM.BIN`、其他 `.bin` 或任何 `.upd`；这一阶段只需要脚本生成的 `ZS99_V15.bin`。
5. 下文把 SD 卡盘符写成 `E:\`，AI 必须先通过 `Get-Volume` / 用户确认实际盘符，绝不能写错盘。

### 5.2 第一阶段：准备 `key` 包

在发布包根目录执行（先干跑，再写入）：

```powershell
python -B .\zs99_tools\zs99_card_prepare.py --step key --sd E:\
python -B .\zs99_tools\zs99_card_prepare.py --step key --sd E:\ --write
```

预期输出包含 `"state": "written_verified"`，卡根出现 `ZS99_V15.bin`，应为：

- 大小：105,846,784 B
- SHA-256：`4e5b6792ab377eb5efd403dbfd3e27016de071923c5043abb894427ff799ea53`

安全弹出 SD 卡并插回相机关机状态的卡槽。

### 5.3 进入 ZS99 服务模式 `04DA:2370`

1. 相机关机，SD 卡在机内。
2. 同时按住：**向右方向键（闪光灯方向）+ MENU/SET + DISP**，再按电源键开机；保持组合键片刻。
3. 用 USB 数据线把相机接到电脑。
4. 在电脑另开一个 PowerShell，先运行监听：

```powershell
powershell -ExecutionPolicy Bypass -File .\zs99_tools\watch_usb.ps1
```

预期出现：

```text
*** SERVICE MODE *** ... PID_2370
```

看到的是普通 `PID_2372` 说明只是普通数据/PTP 模式：关机重试组合键，**不要给 2372 安装驱动，也不要执行任何写入命令**。

5. 首次使用 Zadig：
   - 运行官方 Zadig；
   - `Options` → `List All Devices`；
   - 只选择 `04DA:2370`；
   - 驱动目标选 `WinUSB`，点击 `Replace Driver` / `Install Driver`；
   - 不要动 `04DA:2372` 或其他 USB 设备。

6. 驱动装好后回到发布包目录，先做零写入握手：

```powershell
python -B .\zs99_tools\service_read.py --probe-zero --send
```

无错误即说明 USB 服务通道正常。

7. 只读检查当前信任公钥：

```powershell
$pub = (Get-Content .\project_public_key.json -Raw | ConvertFrom-Json).public_key_le
python -B .\zs99_tools\zs99_pubkey_patch_probe.py --inspect --pub $pub --send
```

- 纯原厂机应得到：`"state": "stock"`、`"block_drift_bytes": 0`、`"pointer": 74193826`（即 `0x046C1BA2`）。
- 若得到 `"state": "target"`：说明项目公钥此前已经写入 Flash，可跳过 5.4，直接关机后做 5.5 `loader`。
- 若得到 `"other"`、`"block_drift"`，或 drift 不为 0：**立即停止，关机重启，不要写任何东西。**

### 5.4 第一阶段：临时替换 RAM 公钥并让相机写入 `key` 包

仅在 5.3 检查为 `stock` 时执行：

```powershell
$pub = (Get-Content .\project_public_key.json -Raw | ConvertFrom-Json).public_key_le
python -B .\zs99_tools\zs99_pubkey_patch_probe.py --apply --pub $pub --send
```

预期：

```text
"state": "target_written_readback_ok"
"writes": 32
```

这只是把本次供电周期内的 RAM 公钥槽换成项目公钥（32 个半字 = 64 B），**还没有写 Flash**。

- 如果输出不是 `target_written_readback_ok`：**绝对不要继续触发更新**。可运行下面的命令把 RAM 公钥写回原厂，或直接关机断电让 RAM 恢复：
  ```powershell
  python -B .\zs99_tools\zs99_pubkey_patch_probe.py --restore --send
  ```
  然后关机，向用户报告错误。
- 成功后的关键规则：**从这一刻到相机完成更新重启前，不要关机、不要拔电池、不要碰 USB 接触。**

接下来：

1. **只拔掉 USB 线，相机保持开机。**
2. 按机背 **PLAYBACK（回放）键**。
3. 屏幕应出现类似「版本1.5 开始版本升级？ 是否」的提示。  
   - 没有提示：不要做任何更新操作，直接正常关机，停止并向用户报告（先检查卡根是否确为 `ZS99_V15.bin`，以及是否有其他 `.bin/.upd`）。
4. 用户确认屏幕提示后，在相机上选择 **是 / Yes**。
5. 相机会用 RAM 中的项目公钥验证 `key` 包、写入 Flash、自动重启。全程不要触摸相机、卡或线。
6. 重启后相机应正常开机、拍照、回放；`Version Disp` 仍显示 Ver.1.5。此时只是信任项目公钥，还没有 NOVA。

### 5.5 第二阶段：准备并写入 `loader` 包

1. 相机关机，取出 SD 卡接电脑。
2. 在发布包根目录执行（先干跑，再写入）：

```powershell
python -B .\zs99_tools\zs99_card_prepare.py --step loader --sd E:\
python -B .\zs99_tools\zs99_card_prepare.py --step loader --sd E:\ --write
```

预期卡根 `ZS99_V15.bin` 为：

- 大小：105,846,784 B
- SHA-256：`dbb5c389a527a4a20adeaefe4b3e802768f2c806442ad48f81bd1e2fdadbedfb`

3. 安全弹出，插回相机，**正常开机**（不需要服务模式）。
4. 按 **PLAYBACK**，屏幕应再次出现「版本1.5 开始版本升级？ 是否」。
5. 用户确认后选择 **是 / Yes**。相机会写入 `loader`（288 B Stage-1 + 一个 `bl 0x04880000` hook）并自动重启。不要触碰相机。
6. 重启后因为卡根还没有 `Z99LDR.BIN`，Stage-1 会自动回退原厂分派器；相机应仍像原厂一样开机。先确认能正常拍照/回放。
7. **立刻把卡根 `ZS99_V15.bin` 移走/删除**，避免下次误触发更新。

到这里，一次性 Flash 安装已经完成。以后不再需要 `key`/`loader`/`restore` 包。

### 5.6 放入最终 NOVA 卡文件

相机关机，SD 卡接电脑。确认卡根没有 `ZS99_V15.bin`，然后：

```powershell
Copy-Item .\payload\Z99LDR.BIN    E:\Z99LDR.BIN    -Force
Copy-Item .\payload\NOVALUTS.BIN  E:\NOVALUTS.BIN  -Force
Copy-Item .\payload\NOVAFILM.BIN  E:\NOVAFILM.BIN  -Force
Copy-Item .\payload\NOVAWM.BIN    E:\NOVAWM.BIN    -Force
if (-not (Test-Path -LiteralPath 'E:\LUTS')) { Copy-Item -LiteralPath '.\payload\LUTS' -Destination 'E:\LUTS' -Recurse }
Get-FileHash E:\Z99LDR.BIN   -Algorithm SHA256
Get-FileHash E:\NOVALUTS.BIN -Algorithm SHA256
Get-FileHash E:\NOVAFILM.BIN -Algorithm SHA256
Get-FileHash E:\NOVAWM.BIN   -Algorithm SHA256
```

预期（`LUTS` 目录只复制说明 TXT，不会删除已有 LUT 文件）：

- `Z99LDR.BIN`：`CBF5A80A72F4EBA2D2884ABABA13BDE02C0E1CEC430D548FEB649E0CFFD3DEC4`，**524,128 B**
- `NOVALUTS.BIN`：`BD14ACF9EEC5BE24B6E6BA1F49C0D7B253EA66FE0B229AA640FE01D9875343A8`，**721,120 B**
- `NOVAFILM.BIN`：`56D02F11639FDF6D43AC219C5933CBA11D8590F637451066C42CF447B5B0D7DB`，**52,504 B**
- `NOVAWM.BIN`：`3FB0566F38FF8D00D37DA24B25AEC387E2319E88C87D9B6E5C397ECA874C3E04`，**38,016 B**

安全弹出；扣电池 + 拔卡冷复位 15–20 秒，插卡开机。正常取景后**长按 DISP 约 0.6–1 秒**，应出现 NOVA 主界面。

首次打开 NOVA 时会懒加载约 721 KiB 的 `NOVALUTS.BIN`，稍等片刻属正常。关闭 NOVA 后等 1–2 秒再关机，让 `NOVA.CFG` 写完。

---

## 6. 可选：卡上 Live LUT、8.3 文件名与 NAMES.TXT

1. 卡根新建文件夹 `LUTS`。
2. 放入**标准 3D `.cube` 文本 LUT**，并把扩展名改成大写 `.CUB`（不是 `.cube`）。
3. 文件名必须符合 8.3 规则：**点前最多 8 个英文字母或数字**，例如 `PORTRA4.CUB`、`KODAK50.CUB`、`LUT00001.CUB`。
4. 卡上 LUT 与 `LUTnn.GX3` 共用 **80 个槽位**，不要放超过 80 个。
5. 可选中文/自定义显示名：在 `LUTS` 里新建 UTF-8 文本 `NAMES.TXT`，每行写 `原文件名=显示名`：

```text
# 行首 # 或 ; 是注释
PORTRA4=柯达波特拉
KODAK50=柯达50
```

规则：

- 左边写 `LUTS` 内的文件名但不写 `.CUB`，大小写均可；右边是 NOVA 中显示的名字。
- 右边显示名必须小于 20 字节；中文 UTF-8 每字约 3 字节，建议不超过 6 个汉字。
- 保存后重启或重新打开 NOVA 生效；实际文件仍保持 8.3 名称。

6. 在 NOVA 进入 **实时LUT → 卡上 LUT 设置**：
   - `LUT 计数` 显示当前卡上 LUT 数量与 80 槽上限；
   - `载入卡上 LUT`：进入导入页面，显示当前文件、进度、成功/失败数。前 16 个空闲导入槽会转换为 `LUTnn.GX3`，转换成功后**会删除源 `.CUB`**；其余文件保留为 `.CUB` 并生成 `.GXC` 缓存；
   - `卸载卡上 LUT`：选择条目删除（GX3 或 CUB/GXC）；
   - `卡上 LUT 输入基底`：在当前卡上 LUT 的 `V-Log L` / `Camera style` 之间切换，不应退出 NOVA。
   - `卡内 LUT 类型`：只接受 `.CUB`，`.cube` 需先改扩展名；`.GXC` 是程序生成的缓存，不要手动编辑。
7. **导入前先备份整个 `LUTS` 文件夹**，因为成功转换为 GX3 时会删除源 `.CUB`。
8. Live LUT 同时保留 328 条内置条目（326 条 `NOVALUTS.BIN` 数据 + 2 条 V-Log），卡上 LUT 会单独出现在卡上分组。

---

## 7. 卡根最终文件形态

```text
SD 卡根\
├─ DCIM\
├─ Z99LDR.BIN         ← 必须，NOVA v1.1.1 主体
├─ NOVALUTS.BIN       ← 必须，彩色胶片与内置 LUT 数据包
├─ NOVAFILM.BIN       ← 必须，徕卡/理光等扩展胶片表
├─ NOVAWM.BIN         ← 必须，水印字体与图案数据包
├─ LUTS\              ← 可选
│  ├─ PORTRA4.CUB
│  ├─ KODAK50.CUB
│  └─ NAMES.TXT       ← 可选，UTF-8 显示别名
├─ NOVA.CFG           ← NOVA 自动生成/保存
└─ NOVA.NEW           ← NOVA 自动生成的备用配置
```

卡根不要保留 `ZS99_V15.bin`、旧的 `Z99VDPROBE.BIN` / `Z99DIAG.BIN` / 其他诊断包，也不要混用其他机型或其他 ZS99 固件版本的 `Z99LDR.BIN`。升级自 v1.0.0 时，建议保留 `NOVA.CFG`；若希望恢复全部默认设置，可把 `NOVA.CFG`、`NOVA.NEW` 移走后重启。

---

## 8. 基本使用

- **打开/关闭 NOVA**：默认长按 `DISP` 约 0.6–1 秒；也可在 界面设置 → Open NOVA with 改为 Hold MENU / Hold Fn1。`PLAY` 是通用返回键，主页再按一次关闭 NOVA。半按快门会退出 NOVA 并回到原厂对焦/拍摄。
- **主界面**：左侧胶片卡片（已加载时显示胶卷图标和名称）；右侧 2×2 为 `实时LUT / 界面设置 / 工具 / 关于`。主界面按物理 **FN2** 可快速弹出 `HDF高光扩散柔化` 状态气泡；英文界面为 `HDF Diffusion`。
- **胶片界面**：
  - `FN3` 在类型分类与品牌分类之间切换；品牌分类包含 收藏、徕卡、理光GR、柯达、富士、伊尔福、爱克发、电影卷、乐魔、禄来、宝丽来、LUMIX、NOVA 实验室等。
  - `FN2` 收藏/取消当前胶片；实心星标只在收藏之外的分类显示。
  - `FN1` 在立体胶卷横排与 4×3 列表网格之间切换；再次进入会定位到当前已加载胶片。
  - 胶片页的 `HDF 高光扩散柔化` 按钮也会打开同一 HDF 状态气泡。
  - 已加载胶片再次确认即卸载；任意胶片选中后再确认也可卸载，不需要专用“卸胶卷”项。
  - 右上角“眼睛”是 Peek 预览按钮：点按收起菜单露出取景，左右切换胶片看实时效果。
- **微调页**：光效（HDF 高光扩散柔化）、颗粒与纹理（颗粒、彩色颗粒、正片/负片曲线、颗粒尺寸）、水印与参数（水印、拍摄参数）、胶片强度/扫描版本/白平衡、色调与色彩混合。
- **水印与参数**：设置 → 微调 → 水印与参数。水印需要 `NOVAWM.BIN`；拍摄参数可叠加快门/ISO/焦距等，自动挡也可显示相机实际参数。水印与参数、HDF、颗粒均为照片效果。
- **连拍注意**：`HDF`、`颗粒`、`水印与参数` 这几项在连拍照片时建议关闭（界面小标题也会提示“连拍照片需关闭”）。如果连续请求与上一张处理重叠，NOVA 会把重叠帧保底走原厂路径，避免花屏；单独拍摄和非重叠帧正常套用。
- **实时LUT**：内置 328 条（326 + 2 V-Log）；卡上 LUT 在 `实时LUT → 卡上 LUT 设置` 管理与切换输入基底，不透明度/关闭 LUT 可用 FN2 快捷气泡。
- **界面设置**：语言、主题强调色、呼出快捷键、状态条、启动提示、触控、面板透明度等，退出 NOVA 后等待 1–2 秒自动保存到 `NOVA.CFG` / `NOVA.NEW`。
- **自动息屏**：NOVA 内按键/触摸会按“最后输入时间”续期原厂息屏定时器；停止操作达到相机设定时间后仍正常息屏。
- **关于页**：显示 `DC-ZS99`、`V1.5`、快门计数、开机计数、`Port by aq86043`、`Based on NOVA by frxncyyy`。
- **临时停用 NOVA**：关机后把卡根 `Z99LDR.BIN` 移走/改名，再开机回退原厂；要清空个人设置可同时移走 `NOVA.CFG` / `NOVA.NEW`。

---

## 9. 完整恢复原厂（卸载 loader 与项目公钥）

> 前提：相机仍能正常开机并进入官方更新器。此恢复包不是独立救砖工具。  
> `zs99_pubkey_patch_probe.py --restore` 只恢复**本次供电 RAM** 的公钥，不是完整卸载；完整卸载必须使用下面的 `restore` 更新包。

1. 备份照片。相机关机，取出 SD 卡接电脑。
2. **把卡根 `Z99LDR.BIN`、`NOVALUTS.BIN`、`NOVAFILM.BIN`、`NOVAWM.BIN`、`LUTS`、`NOVA.CFG`、`NOVA.NEW` 全部移走**；卡根只保留 `DCIM`，确认没有其他 `.bin` / `.upd`。
3. 在发布包根目录执行（先干跑，再写入）：

```powershell
python -B .\zs99_tools\zs99_card_prepare.py --step restore --sd E:\
python -B .\zs99_tools\zs99_card_prepare.py --step restore --sd E:\ --write
```

预期 `ZS99_V15.bin`：

- 大小：105,846,784 B
- SHA-256：`68cedaeccd137d4d1eae2b5107d9d491f265c79bf7427c57af561dffccd59e01`

4. 安全弹出，插回相机，正常开机，按 **PLAYBACK**。应出现版本升级提示。
5. 用户确认后选择 **是 / Yes**。相机用当前仍信任的项目公钥验证 restore 包，写回官方 V1.5 的 33 个组件、原厂 Panasonic 公钥，并去掉 Stage-1 hook，然后重启。
6. 重启后应完全回到原厂 V1.5。删除卡根 `ZS99_V15.bin`。
7. 恢复完成后项目公钥已不在 Flash；若以后想再装 NOVA，必须重新从第 5 节开始。

---

## 10. 常见问题

| 现象 | 原因/处理 |
|---|---|
| `watch_usb.ps1` 只看到 `04DA:2372` | 这是普通 USB 模式。关机后重按 `RIGHT + MENU/SET + DISP + 电源`，看是否出现 `PID_2370`；不要给 2372 装 WinUSB。 |
| 看不到 `04DA:2370` | 换可靠数据线/USB 口，确认模式转盘位置、电池电量；先启动监听再插线；仍不行就停止，不要尝试其他写入。 |
| `service_read.py --probe-zero --send` 打不开设备 | 关闭其他占用相机的程序；确认 Zadig 绑定的是 `04DA:2370`；以管理员 PowerShell 重试。 |
| 公钥检查出现 `block_drift` / `other` | 机器状态不符合预期，立即关机重启，不要继续写 Flash。 |
| `--apply` 后不是 `target_written_readback_ok` | 不要触发更新；运行 `--restore --send` 或关机让 RAM 恢复原厂，然后排查。 |
| 拔 USB 按 PLAYBACK 没出现升级提示 | 不进行更新，正常关机。检查卡根是否精确为 `ZS99_V15.bin`、哈希是否正确、是否有其他 `.bin/.upd`；重新按流程。 |
| 相机报签名无效/版本错误 | 包损坏或不是 V1.5。不要继续；核对 SHA-256 和相机版本。 |
| 升级后长按 DISP 没 NOVA | 确认四个文件 `Z99LDR.BIN`、`NOVALUTS.BIN`、`NOVAFILM.BIN`、`NOVAWM.BIN` 都在卡根且哈希正确；扣电池+拔卡 15–20 秒冷复位；长按约 1 秒。若仍无效，不要重复乱刷，记录现象。 |
| `NOVA 1.0版本备份文件 可自行删除` 是什么？ | v1.1.1 AI 升级前自动保存的 v1.0 旧文件备份，不参与 NOVA 运行；确认 v1.1.1 稳定后可自行删除，需要回退时把其中旧文件复制回卡根。 |
| 卡根没有 `LUTS` 文件夹 | 正常，内置 328 条 LUT 不需要它；只有使用卡上 LUT 才需要。v1.1.1 发布包的 `payload\LUTS` 内有说明 TXT，AI 会在不存在时创建，已有则保留用户 LUT。 |
| 放入某版 payload 后开机黑屏/卡死 | 扣电池，取出 SD 卡，移走/改名 `Z99LDR.BIN`，再开机应回退原厂；把 payload 哈希和现象反馈给作者。 |
| 彩色胶片没有效果/无法加载 | 卡根缺少或损坏 `NOVALUTS.BIN`；重新复制并核对哈希。 |
| 徕卡/理光等扩展胶片缺失 | 卡根缺少或损坏 `NOVAFILM.BIN`；重新复制并核对哈希。 |
| 水印设置提示缺少 `NOVAWM.BIN` | 卡根缺少 `NOVAWM.BIN`；复制并核对哈希。 |
| Live LUT 看不到卡上 LUT | 确认目录名为 `LUTS`，文件扩展名为 `.CUB`，文件名符合 8.3（点前最多 8 个英文字母/数字），总数不超过 80；重启/重开 NOVA。 |
| 导入卡上 LUT 后源 `.CUB` 不见了 | 正常：成功转换为 `LUTnn.GX3` 后会删除源 `.CUB`；所以导入前要备份整个 `LUTS`。 |
| 切换输入基底会退出 NOVA | 这是旧版问题；确认 `Z99LDR.BIN` SHA-256 为 `08011B34...`。 |
| 设置重启后恢复默认 | 退出 NOVA 后至少等 1–2 秒再关机；确认卡没有写保护、空间充足。 |
| HDF/颗粒/水印连拍花屏或有异常 | 关闭 `HDF`、`颗粒`、`水印与参数` 后再连拍；v1.1.1 已修复全关时常驻 JPEG 钩子和重叠请求打断在途任务的问题。 |
| LUMIX 分类只有 14 项且没有“相机原厂格调” | 正常。选中任意胶片后再按确认即可卸载，不需要伪胶片项。 |

---

## 11. 给 AI 助手的执行约束（必须遵守）

1. **先完整阅读本文件**，再开始任何操作；不要凭记忆改路径、包名或哈希。当前版本为 **ZS99 NOVA v1.1.1**。
2. 先运行 `verify_release.ps1`。任何哈希/文件缺失都必须停止。
3. 先向用户确认第 2 节的 5 项。没有确认相机为 DC-ZS99、Ver.1.5、电池满、照片已备份、SD 卡为相机格式化卡时，不执行 Flash 安装。
4. **未经用户明确同意，不运行任何带 `--write` 或 `--send` 的命令。** 每一步先说明目的、命令和预期输出，再等用户确认。
5. `--write` 前必须确认 SD 卡盘符、`DCIM` 存在、目标卷可移动且容量合理；绝不写到系统盘或错误盘符。
6. `--send` 前必须确认 Windows 只枚举到 `USB\VID_04DA&PID_2370`；不得对 `2372` 操作。
7. 不要索取、保存、上传或打印任何私钥文件。首次公钥替换必须用本包里的公开 `project_public_key.json` 和 `--pub $pub`，不要用 `--key`。
8. 只使用本包已签名的 `work\packages\{key,loader,restore}\ZS99_V15.bin`。不要重新构建、修改、重新签名安装包。
9. `zs99_pubkey_patch_probe.py --apply` 只影响本次供电 RAM。成功后到相机完成更新重启前，必须提醒用户保持供电并不要拔线/拔电池。
10. 每次 Flash 更新后，先让用户确认相机可以正常开机、拍照、回放，再做下一步。任何报错、黑屏、提示不符或 drifts 都立即停止。
11. 不要把 `zs99_pubkey_patch_probe.py --restore` 当成完整卸载；完整卸载只能走 `zs99_card_prepare.py --step restore` 的 `restore` 包。
12. **若用户相机已经装过本项目 / NOVA 能打开：绝不重复刷 key/loader。先用卡根 `Z99LDR.BIN` 哈希判断版本：v1.1.0 只替换 `payload\Z99LDR.BIN`；v1.0.0 或其他旧 NOVA 在备份后替换四个 `payload` 文件；已是 v1.1.1 则停止。**
13. 如用户要更新卡上 LUT，先提醒备份 `LUTS`；导入成功会删除已转换的源 `.CUB`。
14. 发现任何哈希不符、设备异常、文件缺失或教程预期不一致，立即停止，不要自行寻找替代写入方法。
15. 升级前必须先请用户插卡并告知实际 SD 盘符，确认不是系统盘且卡根有 `DCIM`；未经用户确认不得创建目录、备份或覆盖文件。
16. v1.1.0 用户：先备份到 `NOVA 1.1.0版本备份文件 可自行删除`，只替换 `Z99LDR.BIN`。v1.0.0 或其他旧用户：先备份到 `NOVA 1.0版本备份文件 可自行删除`，再更新卡文件；任何同名备份目录已存在时先询问，不得覆盖旧备份；`LUTS` 已存在时绝不删除或覆盖用户的 `.CUB / .GXC / NAMES.TXT`。

---

## 12. 关键文件校验值汇总

| 文件 | 大小 | SHA-256 |
|---|---:|---|
| `payload\Z99LDR.BIN` | 524,128 B | `CBF5A80A72F4EBA2D2884ABABA13BDE02C0E1CEC430D548FEB649E0CFFD3DEC4` |
| `payload\NOVALUTS.BIN` | 721,120 B | `BD14ACF9EEC5BE24B6E6BA1F49C0D7B253EA66FE0B229AA640FE01D9875343A8` |
| `payload\NOVAFILM.BIN` | 52,504 B | `56D02F11639FDF6D43AC219C5933CBA11D8590F637451066C42CF447B5B0D7DB` |
| `payload\NOVAWM.BIN` | 38,016 B | `3FB0566F38FF8D00D37DA24B25AEC387E2319E88C87D9B6E5C397ECA874C3E04` |
| `work\official_v15_plain\03_program.bin` | 9,830,400 B | `A517965BB4CAE077B41FBBE314DBF20877B494382F8FC5477EF5CD92D1C6DFFD` |
| `work\packages\key\ZS99_V15.bin` | 105,846,784 B | `4e5b6792ab377eb5efd403dbfd3e27016de071923c5043abb894427ff799ea53` |
| `work\packages\loader\ZS99_V15.bin` | 105,846,784 B | `dbb5c389a527a4a20adeaefe4b3e802768f2c806442ad48f81bd1e2fdadbedfb` |
| `work\packages\restore\ZS99_V15.bin` | 105,846,784 B | `68cedaeccd137d4d1eae2b5107d9d491f265c79bf7427c57af561dffccd59e01` |
| 项目公钥（公开） `public_key_le` | 64 B | `fc2657f67e50b68573ea28b08bde5bf9f043194b0ec43c0adb2b7eddc37989cd` |

项目公钥公开值：

```text
a0b8914011acc6bb901d0cb6aab288d9f6e2bfea163313573e841bc88ee98999965a80d5c4888a9cbed079a3b5afd2f96fc539c390de3f6b2dfcc29ddd34f6e3
```

---

## 13. 致谢与声明

- NOVA upstream：`frxncyyy`
- G100D 移植参考：`SodaPromise/nova-on-g100d`
- ZS99 / DC2242 移植与适配：`aq86043`
- 本项目仅为个人研究/社区分享，与 Panasonic 无关联；刷机风险由使用者自行承担。