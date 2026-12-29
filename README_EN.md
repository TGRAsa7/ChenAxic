# <img src="assets/logo.jpg" width="40" align="top"/> ChenAxic — Android Flashing Tool
[![简体中文](https://img.shields.io/badge/Language-中文-blue)](./README.md) [![English](https://img.shields.io/badge/Language-English-brightgreen)](./README_EN.md)
[![Website](https://img.shields.io/badge/Website-tgrasa7.github.io-orange)](https://tgrasa7.github.io/)
An Android flashing tool built on **Jetpack Compose + MIUIX (HyperOS style)**, supporting **Fastboot / ADB / 9008 (EDL)** modes.
## ⚠️ Closed-Source Notice
> This project is **closed-source**. Decompilation, derivative works, and commercial use are strictly prohibited.

---
## 📋 Project Info
| Item | Value |
|---|---|
| Package | `com.ChenXluk.org` |
| UI | Jetpack Compose + **MIUIX** (HyperOS component library) |
| Requirements | Android 10+ (minSdk 29), **root / su** required |

---

## 🛠️ Main Features
### Flashing
- **Mi Flash-style flashing** — scans the directory and runs the `*.sh` script
- **Fastboot / FastbootD flashing** — flash boot / dtbo / init_boot / recovery and other partitions
- **ADB Sideload** — supports ROM packages and AnyKernel3
- **Oplus Flash** — normal flashing / FastbootD-only full flashing (OPPO / Realme / OnePlus, via the fastboot channel)
- **Flash KernelSU** — patches init_boot / boot and flashes it in one step
- **Reboot** — reboot to various modes via ADB / Fastboot
- **Qualcomm QDL (9008 EDL)** — see below

### Qualcomm QDL Panel (9008 EDL)
- **Brand / SoC quick select** — detects the auth type and fills in the programmer files automatically
- **Oplus auth** — VIP auth (melf + Digest.elf + Sign.bin) and Token auth
- **QFIL flashing** — flash by rawprogram / patch XML
- **Oplus full-package flashing** — builds super.img, switches slots, optional data wipe
- **Oplus super.img merge**
- **Partition read / write** — detect the partition table, then flash / extract / erase per partition
- **Dry-run** — simulate without connecting a device
- **A/B slots** — read the active slot and switch slots
- **Protection** — skip userdata / persist / ocdt, protect LUN5
- **Run options** — storage type (UFS / eMMC / NAND / NVMe / SPI NOR), debug mode, GPT spoofing
- **Restore GPT (debug)** — flash the official GPT to repair a damaged partition table (testing, UFS only)

### Tools
#### File handling
- **7z extract** — 7z / ZIP / RAR / TAR / ISO / DMG and more
- **Zstd extract** — single `.zst` file
- **Payload Dumper** — extract payload.bin or download from an OTA link

#### Device debugging
- **ADB / Fastboot tools** — common commands, with log saving and task termination
- **Device info** — detailed information about the connected device
- **Install APK**
- **Screen mirroring** — project the device screen to this phone via ADB
- **Xiaomi unlock** — official Bootloader unlock
- **Quick links** — common flashing resources and ROM download links
- **Flash Storage** — read UFS / eMMC storage information with a loader file (Xiaomi devices should use a factory loader such as xbl_s_devprg_ns.melf)
- **Built-in terminal**

### Personalization
- Multi-language (简体中文 / 繁體中文 / English)
- Theme settings (key color / Monet color, light / dark mode, pure black background, page scale, gestures)
- Blur effect (top bar and bottom bar)
- App wallpaper, background wallpaper blur, and card/option opacity adjustment
- Device sound style (Ubuntu / Windows)
- Keep-alive, automatic update check
---
## 💡 Notes
- Flashing is risky. Please confirm the model and files match before operating. **Any loss caused by using this tool is the user's own responsibility.**
- This tool is for personal device maintenance and learning only. **Illegal use is strictly prohibited.**

---
## 🌐 Related
- [Jetpack Compose Documentation](https://developer.android.com/jetpack/compose)
- [MIUIX - HyperOS Compose Component Library](https://github.com/miuix-kotlin-multiplatform/miuix)