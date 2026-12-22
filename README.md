# Hackintosh OpenCore EFI (i7-10700K / RX 6600 XT / macOS Sequoia 15.8.4)

本仓库为黑苹果（Hackintosh）OpenCore EFI 配置备份，已对 `EFI/OC/config.plist` 中的个人三码与网卡 MAC 地址进行脱敏处理。

> **重要提示**：使用前请先通过 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 重新生成 `iMac20,1` 的三码，并填写到 `EFI/OC/config.plist` 的 `PlatformInfo -> Generic` 中：
> - `MLB`
> - `SystemSerialNumber`
> - `SystemUUID`
> - `ROM`

---

## 硬件配置

| 组件 | 型号 / 说明 |
| --- | --- |
| **系统版本** | macOS Sequoia 15.8.4 (`24H326`) |
| **SMBIOS 机型** | `iMac20,1` |
| **处理器 (CPU)** | Intel Core i7-10700K @ 3.80GHz (Comet Lake) |
| **核显 (iGPU)** | Intel UHD Graphics 630 (用于无头计算/硬解加速) |
| **独显 (dGPU)** | AMD Radeon RX 6600 XT 8GB (Navi 23) |
| **有线网卡** | Intel I219V11 Gigabit Ethernet (`IntelMausi`) |
| **无线网卡** | Broadcom 网卡 (`IOSkywalkFamily` + `IO80211FamilyLegacy` + `AirPortBrcmNIC` + `AMFIPass`) |
| **板载声卡** | `AppleALC` (`alcid=3`) |

---

## 主要配置说明

- **启动参数 (`boot-args`)**：
  ```text
  agdpmod=pikera shikigva=80 alcid=3 rtcfx_exclude=80-AB
  ```
- **SIP (`csr-active-config`)**：`03080000`（适配 OCLP / Broadcom Wi-Fi Root Patch）
- **ACPI 补丁 (`EFI/OC/ACPI`)**：
  - `SSDT-AWAC.aml`
  - `SSDT-EC-USBX-DESKTOP.aml`
  - `SSDT-PLUG-DRTNIA.aml`
  - `SSDT-RHUB.aml`
- **已启用驱动 (`EFI/OC/Kexts`)**：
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
