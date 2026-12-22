# ASUS TUF GAMING Z490-PLUS Hackintosh OpenCore EFI

适用于 **华硕 ASUS TUF GAMING Z490-PLUS + Intel Core i7-10700K + AMD Radeon RX 6600 XT** 的黑苹果（Hackintosh）OpenCore EFI 配置，已实测稳定运行 **macOS Sequoia 15.8.4 (`24H326`)**。

> **重要提醒（使用前必看）**：
> 本仓库 `EFI/OC/config.plist` 已对个人三码和网卡 MAC 地址做脱敏处理。使用前请务必使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 重新生成 `iMac20,1` 的三码，并填入 `PlatformInfo -> Generic`：
> - `MLB`
> - `SystemSerialNumber`
> - `SystemUUID`
> - `ROM`

---

## 硬件配置 (Hardware Specifications)

| 组件 | 型号 / 参数 | 驱动 / 说明 |
| --- | --- | --- |
| **系统版本** | macOS Sequoia 15.8.4 (`24H326`) | 实测稳定运行 |
| **SMBIOS 机型** | `iMac20,1` | Comet Lake 台式机标准机型 |
| **主板 (Motherboard)** | **ASUS TUF GAMING Z490-PLUS** (Intel Z490) | 华硕 Z490-PLUS |
| **处理器 (CPU)** | Intel Core i7-10700K @ 3.80GHz (Comet Lake) | 变频、睿频正常 |
| **核显 (iGPU)** | Intel UHD Graphics 630 | 无头模式（辅助计算/硬解） |
| **独显 (dGPU)** | AMD Radeon RX 6600 XT 8GB (Navi 23) | 免驱 + `agdpmod=pikera`，Metal 3 正常 |
| **有线网卡 (Ethernet)** | Intel I219-V Gigabit Ethernet | `IntelMausi.kext` |
| **无线 & 蓝牙 (Wi-Fi / BT)** | Apple Broadcom BCM94360 (`0x14E4, 0x111` / `BCM_20702B0`) | `IOSkywalkFamily` + `IO80211FamilyLegacy` + `AMFIPass` + OCLP Root Patch |
| **板载声卡 (Audio)** | Realtek ALC S1200A | `AppleALC.kext` (`alcid=3`) |
| **固态硬盘 (NVMe)** | Samsung NVMe SSD (`144d:a808`) | `NVMeFix.kext` |
| **USB 定制** | 已完成端口定制 | `USBToolBox.kext` + `UTBMap.kext` |

---

## 功能支持状态 (What Works / Notes)

### 正常工作 (Working)
- [x] **CPU 变频与电源管理**：`SSDT-PLUG-DRTNIA` + `VirtualSMC` / `SMCProcessor` / `SMCSuperIO`
- [x] **RX 6600 XT 显卡加速与传感**：Metal 3、多分辨率 HiDPI、120Hz 高刷、`RadeonSensor` + `SMCRadeonGPU`
- [x] **有线千兆网络**：Intel I219-V 正常
- [x] **原生苹果生态（无线 / 蓝牙）**：Wi-Fi 5GHz、蓝牙、隔空投送（AirDrop）、连续互通相机、接力（Handoff）均支持
- [x] **板载 3.5mm 音频输入输出**：`AppleALC` (`alcid=3`) 正常
- [x] **USB 端口**：已通过 USBToolBox 完成定制（建议更换机箱/扩展卡后按自己主板口重新映射）
- [x] **RTC 修复**：`RTCMemoryFixup` + `rtcfx_exclude=80-AB`，解决华硕 Z490 睡眠/重启 BIOS 报错

### 注意事项 (Notes)
- **Broadcom 无线网卡（macOS 14 Sonoma / 15 Sequoia）**：本配置已包含 `AMFIPass`、`IOSkywalkFamily`、`IO80211FamilyLegacy` 及 `csr-active-config = 03080000`，安装/升级系统后需运行 [OpenCore Legacy Patcher (OCLP)](https://github.com/dortania/OpenCore-Legacy-Patcher) 打一次 **Root Patch** 即可恢复原生博通 Wi-Fi。
- **Apple Watch 原生自动解锁（已知限制）**：在 macOS 15 Sequoia + OCLP 博通根补丁环境下，系统设置中开关虽可打开，但因缺少 T2 / Apple Silicon 安全隔区认证密钥及旧版驱动限制，锁屏时无法实际完成测距解锁。如需蓝牙靠近自动解锁，可使用第三方开源工具（如 `BLEUnlock`）。
- **Apple Music 无损 / DRM 播放**：如在 `iMac20,1` + 核显/独显环境下遇到 Apple Music 卡在 `0:00`（FairPlay DRM 报错），可在终端执行：
  ```bash
  defaults write com.apple.AppleGVA gvaForceAMDKE -boolean yes
  ```
  重启音乐 App 即可解决。

---

## BIOS 推荐设置 (ASUS TUF GAMING Z490-PLUS)

参考 Dortania Comet Lake 指南，建议按以下设置配置主板 BIOS：

**关闭 (Disable)**
- `Fast Boot`（快速启动）
- `Secure Boot`（安全启动 → 选择 `Other OS` 或清除密钥）
- `CFG Lock`（若 BIOS 无此项，OpenCore 已启用相应 Quirk）
- `VT-d`（或开启时配合 `DisableIoMapper`）
- `CSM (Compatibility Support Module)`
- `Intel SGX`

**开启 (Enable)**
- `Above 4G Decoding`（大于 4G 地址空间解码）
- `Hyper-Threading`（超线程）
- `XHCI Hand-off`
- `SATA Mode`: `AHCI`
- `OS Type`: `Other OS`
- 首选显卡设为 `PEG`（独显），如需核显辅助加速可同时开启 `iGPU Multi-Monitor`

---

## 主要配置与驱动清单 (Kexts & ACPI)

- **启动参数 (`boot-args`)**：
  ```text
  agdpmod=pikera shikigva=80 alcid=3 rtcfx_exclude=80-AB
  ```
- **ACPI 补丁 (`EFI/OC/ACPI`)**：
  - `SSDT-AWAC.aml`
  - `SSDT-EC-USBX-DESKTOP.aml`
  - `SSDT-PLUG-DRTNIA.aml`
  - `SSDT-RHUB.aml`
- **Kexts (`EFI/OC/Kexts`)**：
  - `Lilu.kext` (1.7.2)
  - `VirtualSMC.kext` (1.3.8) / `SMCProcessor.kext` (1.3.8) / `SMCSuperIO.kext` (1.3.8)
  - `RadeonSensor.kext` (0.3.3) / `SMCRadeonGPU.kext` (0.3.3)
  - `WhateverGreen.kext` (1.7.1)
  - `AppleALC.kext` (1.9.8)
  - `IntelMausi.kext` (1.0.8)
  - `NVMeFix.kext` (1.1.3)
  - `RTCMemoryFixup.kext` (1.0.7)
  - `USBToolBox.kext` (1.2.0) + `UTBMap.kext` (1.1)
  - `AMFIPass.kext` (1.4.1)
  - `IOSkywalkFamily.kext` (1.0) + `IO80211FamilyLegacy.kext` (12.0) / `AirPortBrcmNIC.kext` (14.0)

---

## 致谢 (Credits)

- [Acidanthera](https://github.com/acidanthera) — OpenCore 及核心 Kexts
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) — OpenCore 安装指南与 OCLP
- [USBToolBox](https://github.com/USBToolBox) — USB 端口定制工具
