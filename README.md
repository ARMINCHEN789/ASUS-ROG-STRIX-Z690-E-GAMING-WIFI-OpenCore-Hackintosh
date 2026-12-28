# ASUS ROG STRIX Z690-E GAMING WIFI OpenCore Hackintosh

华硕 ROG STRIX Z690-E GAMING WIFI 主板的 OpenCore EFI 引导配置，配套 Release 提供可直接使用的 `EFI` 压缩包。

> macOS Tahoe 26.7.3 (25G342) · 12th Gen Intel Core i5-12600K · 32 GB DDR5 6800 MHz · AMD Radeon Pro W6600X (8 GB, Metal 3) · OpenCore 109

**实机驱动状态（完美可用）**

- **显卡**：AMD Radeon Pro W6600X 8 GB，`Metal 3` / QE/CI 完全启用，硬件加速、图形渲染与显示输出正常，外接显示器 `U27G3X (3008 × 1692)` 正常点亮。
- **声卡**：主板板载声卡与 HDMI / DP 数字音频输出正常，系统音频设备识别完整。
- **网卡**：板载 Intel 有线网卡使用 macOS 官方原版 `com.apple.DriverKit-AppleEthernetE1000` DriverKit 驱动，Wi-Fi 与蓝牙均正常工作。
- **隔空投送与连续互通**：AirDrop 隔空投送、Handoff 接力等功能正常可用；VALKYRIE 240×240 USB 副屏可长时间持续投送，稳定运行。

<p align="center">
  <img src="images/04-hardware.jpg" width="640" alt="整机实拍" />
</p>
<p align="center"><sub>整机实拍 · 机箱内副屏实时显示 CPU / GPU 状态</sub></p>

<p align="center">
  <img src="images/01-about-this-hack.png" width="420" alt="About This Hack" />
  <img src="images/02-hackintool-system.png" width="420" alt="Hackintool 系统信息" />
</p>
<p align="center"><sub>About This Hack 概览 · Hackintool 显卡与系统信息（Metal 设备名称：AMD Radeon Pro W6600X）</sub></p>

<p align="center">
  <img src="images/03-system-information.png" width="420" alt="系统信息" />
</p>
<p align="center"><sub>系统信息 · macOS 26.7.3 / MacPro7,1 / OpenCore 109</sub></p>

## 主要特点

- **已清除三码**：`config.plist` 中 `PlatformInfo → Generic` 的 `MLB`、`ROM`、`SystemSerialNumber`、`SystemUUID` 全部留空，`CustomMemory` 为 `false`，`Automatic` 为 `true`。首次启动由 OpenCore 自动生成并写入 NVRAM，不携带任何个人机器序列号，避免与他人重复。
- **启用官方原版有线网卡驱动**：已移除第三方 `IntelLucy.kext`，主板板载 Intel 网卡直接使用 macOS 自带官方原版驱动 `com.apple.DriverKit-AppleEthernetE1000`（DriverKit），无需额外注入 kext，稳定性和系统更新兼容性更好。
- **注入 AMD Radeon Pro W6600X 显卡信息**：通过 `SSDT-W6600X-GPU-SPOOF.aml`（ACPI 重命名 `RX6600XT-to-W6600X`）与 `DeviceProperties` 注入，将 RX 6600 XT 伪装识别为 `AMD Radeon Pro W6600X`，包含 `ATY,DeviceName`、`ATY,FamilyName`、`model`、`ATY,Rom#`、`ATY,EFIVersion`、`hda-gfx` 等完整属性，并补齐 HDMI/DP 音频设备属性，用于驱动加速与显示输出。
- **SMBIOS**：`MacPro7,1`。
- **常用驱动与补丁**：Lilu、VirtualSMC（含 SMCProcessor / SMCSuperIO / SMCRadeonSensors）、CPUFriend + CPUFriendDataProvider、CpuTopologyRebuild、RestrictEvents、Applessd、SimpleBCM、DisplayBrightness、IntelPowerMSR、HybridPM、AMFIPass；ACPI 包含 `SSDT-EC`、`SSDT-PLUG-ALT`、`SSDT-PRW`、`SSDT-SBUS`、`SSDT-RTCAWAC`、`SSDT-ROG-Z690E-XHCI`（USB 25 端口映射）等，已清理旧配置与未使用的临时文件，仅保留当前生效的 SSDT。

## 安装方法

1. 从本仓库 [Releases](../../releases) 下载最新的 `EFI-OpenCore-ROG-STRIX-Z690-E-GAMING-WIFI.zip`。
2. 解压得到 `EFI` 文件夹，确认目录结构为 `EFI/BOOT/BOOTx64.efi` 与 `EFI/OC/config.plist`。
3. 将 `EFI` 复制到 EFI 系统分区（ESP）根目录，替换原有 `EFI`（建议先备份原 EFI）。
   - Windows 下可用 DiskGenius 挂载 ESP；macOS 下可用 `mount -t msdos /dev/diskNs1 /Volumes/EFI` 挂载。
4. 重启进入 BIOS，选择 `UEFI: OpenCore` 引导，或在 Windows 中用 `bcdboot` / 引导项添加 OpenCore。
5. 首次进入系统后可在 OpenCore BootPicker 中选择 `ResetNVRAM` 一次，让自动生成的三码正常写入。

## 目录结构

```
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/        # SSDT 补丁（含 W6600X 显卡欺骗、USB 端口映射、EC 等）
    ├── Drivers/     # OpenCanopy、OpenRuntime、HfsPlus、ResetNvramEntry
    ├── Kexts/       # 驱动扩展
    ├── Resources/   # OpenCanopy 图标与标签资源
    ├── config.plist # OpenCore 主配置（三码已清空）
    └── OpenCore.efi
```

## 注意事项

- 本 EFI 面向 ASUS ROG STRIX Z690-E GAMING WIFI + Intel 12/13 代 + AMD RX 6600 XT（伪装 W6600X）组合，换硬件使用时需自行调整 `config.plist`、ACPI 与 USB 映射。
- 三码已清空，首次启动请让 OpenCore 自动生成；如需使用已有正版授权，请自行填写自己唯一的序列号、MLB 与 ROM。
- 仅供学习交流使用，请遵守 macOS 许可协议，不用于商业用途。
