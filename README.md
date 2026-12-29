# <img src="assets/logo.jpg" width="40" align="top"/> ChenAxic — Android 线刷 / 刷机工具
[![简体中文](https://img.shields.io/badge/语言-简体中文-brightgreen)](./README.md) [![English](https://img.shields.io/badge/语言-English-blue)](./README_EN.md)
[![官方网站](https://img.shields.io/badge/官方网站-tgrasa7.github.io-orange)](https://tgrasa7.github.io/)
基于 **Jetpack Compose + MIUIX（HyperOS 风格）** 的 Android 刷机工具，支持 **Fastboot / ADB / 9008 (EDL)** 多种模式。
## ⚠️ 不开源声明
> 本项目为**闭源软件**，禁止反编译、衍生开发或任何商业用途。

---
## 📋 项目信息
| 项 | 值 |
|---|---|
| 包名 | `com.ChenXluk.org` |
| UI | Jetpack Compose + **MIUIX**（HyperOS 组件库） |
| 要求 | Android 10+（minSdk 29），**需要 root / su** |

---

## 🛠️ 主要功能
### 刷机
- **小米线刷** — 扫描目录中的 `*.sh` 脚本并执行
- **Fastboot / FastbootD 刷入** — 刷写 boot / dtbo / init_boot / recovery 等分区
- **ADB Sideload** 刷入 — 支持卡刷包或 AnyKernel3
- **欧加真线刷（Oplus Flash）** — 常规线刷 / 纯 FastbootD 全量线刷（OPPO / Realme / OnePlus，经 fastboot 通道）
- **刷入 KernelSU** — 一键修补 init_boot / boot 并刷入
- **设备重启** — ADB / Fastboot 重启到多种模式
- **高通 QDL（9008 EDL）**——详见下节

### 高通 QDL 面板（9008 EDL）
- **机型 / 处理器快捷选择** — 自动识别授权类型并填充引导文件
- **欧加授权** — VIP 授权（melf + Digest.elf + Sign.bin）与 Token 鉴权
- **QFIL 线刷** — 按 rawprogram / patch XML 刷写
- **欧加真全量包线刷** — 自动构建 super.img、切换槽位、可选清除数据
- **欧加合成 super.img**
- **分区读写** — 识别分区表，按分区刷入 / 提取 / 擦除
- **模拟刷写（Dry-run）** — 空跑模拟，不连接设备、不真实刷写
- **AB 分区** — 识别活跃槽位、切换槽位
- **保护机制** — 可跳过 userdata / persist / ocdt、保护 LUN5
- **执行参数** — 存储类型（UFS / eMMC / NAND / NVMe / SPI NOR）、调试模式、GPT 伪装
- **还原 GPT（debug）** — 刷入官方 GPT 修复分区表损坏（测试阶段，仅支持 UFS）

### 工具
#### 文件处理
- **7z 解压** — 解压 7z / ZIP / RAR / TAR / ISO / DMG 等格式
- **Zstd 解压** — 解压 `.zst` 单文件
- **Payload Dumper** — 解压 payload.bin 或 OTA 链接在线下载

#### 设备调试
- **ADB 工具 / Fastboot 工具** — 常用快捷指令，支持保存日志与终止任务
- **设备信息** — 查看已连接设备的详细信息
- **安装 APK**
- **投屏** — 通过 ADB 把设备画面投到本机
- **小米解锁** — 官方 Bootloader 解锁
- **快捷链接** — 常用刷机资源与 ROM 下载链接
- **字库查询** — 选择引导文件读取 UFS / eMMC 字库信息（小米设备请使用工厂引导，如 xbl_s_devprg_ns.melf）
- **内置终端**

### 个性化
- 多语言（简体中文 / 繁體中文 / English）
- 主题设置（主题色 / 莫奈取色、深浅模式、纯黑背景、页面缩放、手势）
- 界面模糊（顶栏与底栏模糊效果）
- 应用壁纸、壁纸背景模糊与卡片/选项不透明度调节
- 设备提示音样式（Ubuntu / Windows）
- 保持后台运行、自动检查更新
---
## 💡 说明
- 刷机有风险，操作前请自行确认机型与文件匹配，**因使用本工具造成的任何损失由使用者自行承担**
- 本工具仅供个人设备维护与学习使用，**严禁用于非法用途**

---
## 🌐 相关
- [Jetpack Compose 官方文档](https://developer.android.com/jetpack/compose)
- [MIUIX - HyperOS Compose 组件库](https://github.com/miuix-kotlin-multiplatform/miuix)
