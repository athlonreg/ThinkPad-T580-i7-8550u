# ThinkPad-T580-i7-8550u
ThinkPad T580 i7 8550u Hackintosh

## OpenCore 1.0.8 升级记录

- 本次分支：`update/opencore-1.0.8-tahoe-26.7.3`，目标系统为 macOS Tahoe 26.7.3；尚未在本机验证。
- 引导升级至 OpenCore 1.0.8 RELEASE，补齐配置字段与 `HideVerbose`，移除旧 ApfsDriverLoader，修正 HfsPlus 文件名。
- 更新 Lilu 1.7.2、VirtualSMC/SMCProcessor/SMCSuperIO/SMCBatteryManager/SMCLightSensor 1.3.8、WhateverGreen 1.7.1、AppleALC 1.9.8、NVMeFix 1.1.3、IntelMausi 1.0.8、USBInjectAll 0.7.5。
- 从原 CLOVER 驱动目录恢复 VoodooInput 插件；配置中不存在的 VoodooPS2Trackpad 插件条目已移除，触控板功能仍需实机确认。
- 原 EFI 备份：`Backup/EFI-master-3c5abf4f64ab.zip`，SHA-256 `82e19bbc210e1a202bf53320d8939f73cf8aa01c2cd5c1bc2ae83b1f968e6cc4`。
- 配置 SHA-256：`762abf1808a2fd21f63e529c16a545fd7148fca59585da5ade7914bcd9f4eac5`。
- OpenCore 1.0.8 `ocvalidate` 结果为 `No issues found.`；启用路径和 Kext 文件检查通过。
- 电池、触控板、Wi-Fi、蓝牙、睡眠与 Tahoe 下的音频均未验证。
