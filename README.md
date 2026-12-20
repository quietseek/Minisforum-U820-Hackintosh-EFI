# Minisforum U820 Hackintosh OpenCore EFI (macOS Tahoe 26.7+)

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg)
[![macOS](https://img.shields.io/badge/macOS-Tahoe%2026.7.4%20(25G429)-brightgreen.svg)](https://www.apple.com/macos/)
[![SMBIOS](https://img.shields.io/badge/SMBIOS-Macmini8%2C1-lightgrey.svg)](#)

适用于 **铭凡 Minisforum U820**（Intel Core i5-8279U + Iris Plus Graphics 655 + Intel AX200）的 OpenCore 黑苹果引导配置。已在 **macOS Tahoe 26.7.4 (`25G429`, Darwin 25.6.0)** 实机验证，支持**原生菜单栏 Wi-Fi 6（无需 HeliPort）**与**蓝牙 A2DP 音频正常发声**。

> [!IMPORTANT]
> **使用前必须生成自己的三码（SMBIOS）！**  
> 本仓库 `EFI/OC/config.plist` 中的 `MLB`、`SystemSerialNumber`、`SystemUUID`、`ROM` 已脱敏为占位符。请先用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 或 OpenCore Auxiliary Tools（OCAT）生成属于你自己的 `Macmini8,1` 三码并填入后再启动，以免触发 Apple ID 异常。

---

## 实机截图

<table>
  <tr>
    <td align="center" width="33%">
      <img src="docs/images/about.png" alt="关于本机 - macOS Tahoe 26.7.4" />
      <br /><sub>关于本机（macOS Tahoe 26.7.4 / Iris Plus 655）</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/wifi.png" alt="原生 Wi-Fi 6" />
      <br /><sub>原生 Wi-Fi 6（AirportItlwm 2.4.0，已连接）</sub>
    </td>
    <td align="center" width="33%">
      <img src="docs/images/bluetooth.png" alt="蓝牙与音频输出" />
      <br /><sub>蓝牙与 A2DP 音频（Eric-BlueToolFixup 2.8.1）</sub>
    </td>
  </tr>
</table>

---

## 硬件配置（实测环境）

| 部件 | 型号 / 规格 | 驱动状态 |
| --- | --- | --- |
| **主机型号** | Minisforum U820 | SMBIOS `Macmini8,1` |
| **CPU** | Intel Core i5-8279U @ 2.40GHz（Coffee Lake-U） | 正常，变频/传感正常 |
| **核显** | Intel Iris Plus Graphics 655（1536 MB / Metal 3） | 硬件加速正常 |
| **有线网卡 1 (`en0`)** | Realtek RTL8111 (`10EC:8168`) | `RealtekRTL8111.kext` |
| **有线网卡 2 (`en1`)** | Intel I225-V 2.5GbE (`8086:15F3`) | `AppleIGC.kext` |
| **无线网卡 (`en2`)** | Intel Wi-Fi 6 AX200 (`8086:2723`) | 原生 Wi-Fi 6 (`802.11ax`)，无需 HeliPort |
| **蓝牙** | Intel AX200 USB 蓝牙 (`8087:0029`, `HS06` 内置映射) | 蓝牙开关、连接、A2DP 音频输出正常 |
| **USB 端口** | 全端口已通过 `USBToolBox` + `UTBMap` 定制 | 蓝牙端口已设为 `Internal (255)` |
| **音频** | 板载声卡 (`alcid=82`) / HDMI / 蓝牙音频 | 蓝牙 A2DP / 数字音频正常（见下方说明） |

---

## 工作状态与已知注意事项

### 正常工作
- **macOS Tahoe 26.7.4 (`25G429`)** 启动、日常运行及官方 OTA 增量更新（通过 `RestrictEvents` + `revpatch=sbvmm`）。
- **原生 Wi-Fi 6**：使用 `AirportItlwm.kext`（`laobamac/itlwm` v2.4.0-alpha）直连系统原生 `IO80211Family` / `IOSkywalkFamily` 无线栈，支持右上角原生菜单栏扫描与连接，已通过 `itlwm_he=1` 启用 `802.11ax`（Wi-Fi 6）。
- **蓝牙与音频**：使用 `IntelBluetoothFirmware 2.5.0` + `Eric-BlueToolFixup 2.8.1`（修复 macOS 26 Tahoe 蓝牙音箱/耳机连接后无声问题）。
- **双网口**：Realtek 千兆网口与 Intel I225-V 2.5G 网口均正常驱动。
- **Windows 双系统友好**：已配置 `CustomSMBIOSGuid = true`、`UpdateSMBIOSMode = Custom`，避免 OpenCore 引导 Windows 时污染 SMBIOS 导致 PIN / 激活异常。

### 重要注意事项
1. **原生 Wi-Fi 仅支持 macOS Tahoe 26.4 及以上版本（`MinKernel: 25.4.0`）**：
   - Apple 在 macOS 26.4 修改了 `IO80211Controller` 的内核虚表（vtable）布局，本仓库内置的 `AirportItlwm.kext`（v2.4.0-alpha）针对 **26.4+** 编译。
   - 如果你当前停留在 **macOS 26.0–26.3**，请先通过有线网升级到 **26.7.4+**，或者临时改用 `itlwm.kext` + `HeliPort.app`。
2. **不要同时启用 `IntelBTPatcher.kext`**：
   - `Eric-BlueToolFixup 2.8.1` 已内置 Tahoe 蓝牙修复逻辑，与其上游 README 要求一致，不可再叠加 `IntelBTPatcher.kext`。
3. **关于 `AppleALC` 与模拟音频**：
   - macOS 26 Tahoe 已移除系统原生 `AppleHDA.kext`，蓝牙音频、USB 声卡、HDMI/DP 音频可直接正常使用；如需 3.5mm 模拟音频口，请参考社区最新的 Tahoe 音频补丁方案（如 `SimpleHDA`）。
4. **无线特性限制**：
   - `AirportItlwm` 2.4.0 支持 WPA2-Personal 和 WPA2/WPA3 过渡模式，暂不支持纯 WPA3-Only 与隔空投送（AirDrop / AWDL）。

---

## 核心组件与 Kext 清单

| 组件 | 版本 | 作用 / 来源 |
| --- | --- | --- |
| **OpenCore** | `1.0.8` | 引导加载程序 |
| `Lilu.kext` | `1.7.2` | 核心内核补丁引擎 |
| `VirtualSMC.kext` | `1.3.8` | SMC 模拟（含 `SMCProcessor` / `SMCSuperIO`） |
| `WhateverGreen.kext` | `1.7.1` | Intel 核显驱动补丁 |
| `AirportItlwm.kext` | `2.4.0` (`7204c69`) | Intel AX200 原生 Wi-Fi 6（[laobamac/itlwm](https://github.com/laobamac/itlwm)，Tahoe 26.4+） |
| `IntelBluetoothFirmware.kext` | `2.5.0` | Intel 蓝牙固件加载 |
| `BlueToolFixup.kext` | `2.8.1` | Tahoe 蓝牙协议栈与 A2DP 音频修复（[Ersiter/Eric-BlueToolFixup](https://github.com/Ersiter/Eric-BlueToolFixup)） |
| `AppleIGC.kext` | `1.8` | Intel I225-V 2.5G 网卡驱动 |
| `RealtekRTL8111.kext` | `2.4.2` | Realtek RTL8111 千兆网卡驱动 |
| `USBToolBox.kext` + `UTBMap.kext` | `1.2.0` / `1.1` | Minisforum U820 USB 端口定制 |
| `XHCI-unsupported.kext` | `0.9.2` | USB 控制器兼容 |
| `AMFIPass.kext` | `1.4.1` | AMFI 校验补丁 |
| `RestrictEvents.kext` | `1.1.7` | 配合 `revpatch=sbvmm` 解锁 OTA 系统更新 |
| `NVMeFix.kext` | `1.1.4` | NVMe 电源管理优化 |
| `ECEnabler.kext` | `1.0.6` | 嵌入式控制器支持 |
| `AppleALC.kext` | `1.9.8` | 声卡音频注入 |

---

## BIOS 推荐设置

开机按 **`Del`** 进入 Minisforum U820 的 AMI BIOS（开机按 **`F7`** 可调出一次性启动菜单，方便测试 U 盘或在双系统间快速切换）。请按以下表格核对关键选项（不同 BIOS 版本菜单位置可能略有差异，未找到的选项保持默认即可）：

### 必须关闭（Disable）

| 选项 | 推荐值 | 说明 |
| --- | --- | --- |
| **Secure Boot（安全启动）** | `Disabled` | OpenCore 引导必需关闭 |
| **Fast Boot（快速启动）** | `Disabled` | 避免跳过部分硬件初始化导致 macOS 启动异常 |
| **CSM Support（兼容支持模块）** | `Disabled` | 纯 UEFI 模式引导 |
| **CFG Lock** | `Disabled`（如可见） | 本 EFI 已开启 `AppleXcpmCfgLock = true` 兜底，若 BIOS 无此项可忽略 |
| **Intel SGX** | `Disabled`（如可见） | macOS 不支持 SGX |
| **Wake on LAN（网络唤醒）** | `Disabled` | 防止睡眠异常唤醒 |

### 必须开启 / 指定值（Enable / Set）

| 选项 | 推荐值 | 说明 |
| --- | --- | --- |
| **SATA Mode Selection** | `AHCI` | macOS 识别 SATA 固态硬盘必需 |
| **DVMT Pre-Allocated（显存预分配）** | `64M`（推荐）或更大 | Iris Plus 655 核显驱动关键项（本 EFI 未硬写 `framebuffer-stolenmem`） |
| **DVMT Total Gfx Mem** | `MAX` | 允许核显动态分配最大显存（实测显示 1536 MB） |
| **XHCI Hand-off** | `Enabled` | 确保 USB 3.x 及板载 Intel 蓝牙正常移交给 macOS |
| **Above 4G Decoding** | `Enabled`（如可见） | PCIe 设备地址空间映射推荐开启 |
| **VT-x / Intel Virtualization Technology** | `Enabled` | 支持虚拟化（Docker / 虚拟机） |
| **VT-d** | `Enabled` 或 `Disabled` 均可 | 本 EFI 已开启 `DisableIoMapper = true`，保持开启不影响 Windows WSL2 / 虚拟机 |
| **OS Type / Boot Option** | `UEFI Only` | 优先选择 macOS 所在硬盘的 OpenCore 启动项 |

---

## 安装与使用指南

1. **下载仓库**并准备一个 FAT32 格式的测试 U 盘（强烈建议先用 U 盘验证，再复制到内置硬盘 ESP 分区）。
2. **填入三码**：打开 `EFI/OC/config.plist`，在 `PlatformInfo -> Generic` 下替换以下 4 个字段：
   - `MLB`：`YOUR_MLB` → 你生成的 17 位主板序列号
   - `SystemSerialNumber`：`YOUR_SERIAL` → 你生成的 `Macmini8,1` 序列号
   - `SystemUUID`：`YOUR_UUID` → 你生成的 UUID
   - `ROM`：`000000000000` → 你的有线网卡 MAC 地址（6 字节 Hex）
3. **复制到 ESP 分区**：将整个 `EFI` 文件夹放到 U 盘或 macOS 所在硬盘的 FAT32 ESP 分区根目录。
4. **可选（固定启动项）**：确认从内置 SSD 引导一切正常后，可将 `Misc -> Boot -> LauncherOption` 从 `Disabled` 改为 `Full`，让 OpenCore 自动向主板 UEFI 注册独立启动项。

### Windows + macOS 双系统建议
- 建议将 OpenCore `EFI` 放在 **macOS 所在硬盘的 FAT32 ESP 分区**，不要放在 Windows 的 NTFS 分区中（NTFS 分区在 macOS 下只读，后期维护极易改错 EFI）。
- 若从 OpenCore 菜单启动 Windows 遇到 PIN 失效，可直接在主板 BIOS 快捷键（F7）选择 `Windows Boot Manager` 进入 Windows，或在确认 `CustomSMBIOSGuid = true` 且 `UpdateSMBIOSMode = Custom` 后重置一次 Windows Hello PIN。

---

## 致谢（Credits）

- [Acidanthera](https://github.com/acidanthera) — OpenCorePkg, Lilu, VirtualSMC, WhateverGreen, AppleALC, NVMeFix, RestrictEvents, BrcmPatchRAM
- [OpenIntelWireless](https://github.com/OpenIntelWireless) — itlwm & IntelBluetoothFirmware
- [laobamac/itlwm](https://github.com/laobamac/itlwm) — macOS Sequoia / Tahoe 原生 WCL `AirportItlwm` 移植
- [Ersiter/Eric-BlueToolFixup](https://github.com/Ersiter/Eric-BlueToolFixup) — macOS Tahoe 蓝牙 A2DP 音频修复
- [USBToolBox](https://github.com/USBToolBox) — USB 端口定制工具与驱动
- [dhinakg/AMFIPass](https://github.com/dhinakg/AMFIPass)、[Mieze/RTL8111_driver_for_OS_X](https://github.com/Mieze/RTL8111_driver_for_OS_X)、AppleIGC 开发者

---

## 免责声明与协议

本仓库中的配置脚本与说明文档采用 [MIT License](LICENSE) 开源；`EFI/OC` 目录中包含的 OpenCore 及第三方内核扩展（Kexts）仍遵循其各自上游项目的开源协议。黑苹果配置存在硬件批次差异，操作前请务必备份重要数据与原有 EFI。
