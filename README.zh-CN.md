# Scoop Bucket

[English](README.md) | 简体中文

个人 Scoop bucket，用于存放由 [portable-releases](https://github.com/iceblyte/portable-releases) 构建、重打包或修补的便携版 Windows 软件。

## 仓库

- Scoop bucket（本仓库）：https://github.com/iceblyte/scoop-bucket
- 发布资产与溯源信息：https://github.com/iceblyte/portable-releases

本仓库只负责分发清单：只包含 Scoop manifest 和校验，不存放二进制，也不存放个人配置。

## 使用

```powershell
scoop bucket add iceblyte https://github.com/iceblyte/scoop-bucket
scoop install iceblyte/myfinder-device-battery
```

更新或卸载：

```powershell
scoop update iceblyte/myfinder-device-battery
scoop uninstall iceblyte/myfinder-device-battery
```

BatteryHub 快速开始：

```powershell
scoop install iceblyte/batteryhub
scoop update batteryhub
scoop uninstall iceblyte/batteryhub
```

BatteryHub 的设置和历史数据保存在 Scoop 的 persist 目录（`persist\batteryhub\data`），开始菜单快捷方式位于 `Scoop Apps`，开机自启通过 Startup 文件夹快捷方式实现，不写入注册表。

## 可用清单

| 清单 | 说明 |
| --- | --- |
| `arke` | Arke 0.13.2（快速 GPU 渲染的 Windows 文件管理器）Windows 10/11 x64 便携版 |
| `argus` | Argus 0.8.0（Windows 任务管理器）Windows 10/11 x64 便携版 |
| `autosignbjmf` | 班级魔方自动签到 1.3.3，Windows 10/11 x64（托盘常驻、GPS 定位签到） |
| `batteryhub` | BatteryHub 1.1.5（任务栏显示无线鼠标/耳机/键盘/手柄电量）Windows x64 便携版 |
| `bongocat` | BongoCat 2.4.1（Live2D 桌面陪伴应用）Windows x64 便携版 |
| `bongocat-c` | BongoCat C 1.15.0（C/SDL3 版 Live2D 桌面陪伴应用）Windows x64 便携版 |
| `myfinder-device-battery` | MyFinder Device Battery 1.4.3 的 Windows 10/11 x64 便携离线构建 |
| `openidea` | OpenIDEA 0.1.60（开源 IntelliJ IDEA 风格 IDE）Windows x64 版 |
| `orca` | Orca 1.4.318（Agent 开发环境 / Electron 桌面 IDE）Windows x64 便携版 |
| `nexttodo` | NextTodo 1.0.970（以先后关系为核心的待办应用）Windows x64 便携版 |

`autosignbjmf` 示例：

```powershell
scoop install iceblyte/autosignbjmf
scoop update iceblyte/autosignbjmf
```

## 开始菜单快捷方式

manifest 的 `shortcuts` 字段会让 Scoop 创建开始菜单快捷方式 `班级魔方自动签到.lnk`：

- 当前用户安装：`%APPDATA%\Microsoft\Windows\Start Menu\Programs\Scoop Apps\`
- 全局安装（`scoop install -g`）：`%ProgramData%\Microsoft\Windows\Start Menu\Programs\Scoop Apps\`

它指向 `current` junction，`scoop update` 后仍然有效，`scoop uninstall` 会删除。
这与应用自己在 `Startup`（启动）文件夹里创建的开机自启快捷方式是两回事。

## 开机自启（可选）

Scoop 不管理开机启动项。如需开机启动，请在 `shell:startup` 中创建指向以下路径的快捷方式：

```text
%USERPROFILE%\scoop\apps\myfinder-device-battery\current\outputs\AtkMouseBattery.exe
```

使用 `current` junction 可以让快捷方式在 `scoop update` 后继续有效。之后也可以在 **任务管理器 → 启动应用** 中禁用。

`autosignbjmf` 使用 `persist: data`，配置与日志存放在 `%USERPROFILE%\scoop\persist\autosignbjmf\data`（或自定义 Scoop 根目录），`scoop update` 不会覆盖。首次运行会自己创建开始菜单启动快捷方式（默认开启，可在设置中关闭）；manifest 的 `pre_uninstall` 会在 Scoop 卸载时删除该快捷方式。

`nexttodo` 同样使用 `persist: data`（数据位于 `%USERPROFILE%\scoop\persist\nexttodo\data`），可选的登录时启动通过 Startup 文件夹快捷方式实现（不写注册表，在设置中开关，`pre_uninstall` 卸载时清理），并通过 `bin` 把随包的命令行暴露为 `nexttodo` shim。内置检查更新识别 Scoop 安装后只提示使用 `scoop update nexttodo`。

`arke` 也使用 `persist: data`，设置、日志、缓存与更新存放在 `%USERPROFILE%\scoop\persist\arke\data`，`scoop update` 不会覆盖。manifest 的 `shortcuts` 会在 `Scoop Apps` 中创建 `Arke.lnk` 开始菜单快捷方式。开机自启在设置中可选开启，通过 Startup 文件夹中的 `Arke.lnk` 实现（不写注册表），`pre_uninstall` 会在卸载时删除该快捷方式。内置检查更新识别 Scoop 安装后仅提示执行 `scoop update arke`。发布资产包含 AGPL-3.0 对应源码归档。

`argus` 使用 `persist: data`，设置、历史、日志与更新缓存存放在 `%USERPROFILE%\scoop\persist\argus\data`，`scoop update` 不会覆盖。manifest 的 `shortcuts` 会在 `Scoop Apps` 中创建 `Argus.lnk` 开始菜单快捷方式。开机自启在设置中可选开启，通过 Startup 文件夹中的 `Argus.lnk` 实现（不写注册表），`pre_uninstall` 会在卸载时删除该快捷方式。便携/Scoop 模式下特权服务、管理员运行、任务管理器替换与内核传感器默认不启用且不主动引导；手动启用时会提示会在程序目录外留下持久痕迹。内置检查更新识别 Scoop 安装后仅提示执行 `scoop update argus`。发布资产包含 AGPL-3.0-or-later 对应源码归档。

`batteryhub` 使用 `persist: data`，设置、电量历史与状态快照保存在
`%USERPROFILE%\scoop\persist\batteryhub\data`，`scoop update` 不会覆盖。manifest 的 `shortcuts`
会在 `Scoop Apps` 中创建 `BatteryHub.lnk` 开始菜单快捷方式。开机自启为可选功能，使用 Startup 文件夹中的
`BatteryHub.lnk` 快捷方式（不写注册表）；`pre_uninstall` 会在卸载时删除它。内置检查更新识别 Scoop 后
仅提示 `scoop update batteryhub`；便携版则从 `portable-releases` 更新。发布资产包含 GPL-3.0-only 对应源码归档。

`bongocat` 使用 `persist: data`，配置、模型、日志与更新缓存存放在
`%USERPROFILE%\scoop\persist\bongocat\data`，`scoop update` 不会覆盖。manifest 的 `shortcuts` 会在
`Scoop Apps` 中创建 `BongoCat.lnk` 开始菜单快捷方式。开机自启通过 Startup 文件夹中的 `BongoCat.lnk`
实现（不写注册表），`pre_uninstall` 卸载时删除。内置检查更新识别 Scoop 后仅提示执行
`scoop update bongocat`；便携版则从 `portable-releases` 更新。BongoCat 首次启动会弹出管理员权限
提示（管理员窗口不会把输入传给普通权限进程）：选择「稍后设置」即可保持安装自包含。应用本身不写
注册表，但若在「属性 → 兼容性」中勾选「以管理员身份运行此程序」，Windows 会在注册表
`HKCU\Software\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers` 中保存兼容性标记，该标记
在 `scoop uninstall` 后仍会保留；取消勾选即可清除这项痕迹。

`bongocat-c` 是 C/SDL3 版本，数据位于 `%USERPROFILE%\scoop\persist\bongocat-c\data`，开始菜单快捷方式为
`Scoop Apps\BongoCat C.lnk`，开机自启使用 Startup 文件夹中的 `BongoCat C.lnk`（`pre_uninstall` 清理），
内置更新识别 Scoop 后仅提示 `scoop update bongocat-c`。发布资产包含 AGPL-3.0-only 对应源码归档。
BongoCat C 不要求管理员权限，也不会弹出管理员权限提示；手动以管理员身份运行仍会把数据保存在
persist 目录。若勾选兼容性中的「以管理员身份运行此程序」，同样会在应用目录之外生成
`AppCompatFlags\Layers` 注册表项；为了卸载后无痕，请保持不勾选。

`orca` 使用 `persist: data`，Electron 用户数据、日志、崩溃转储、更新暂存以及 `.orca` 状态目录存放在
`%USERPROFILE%\scoop\persist\orca\data`，`scoop update` 不会覆盖。manifest 的 `shortcuts` 会在
`Scoop Apps` 中创建 `Orca.lnk` 开始菜单快捷方式。Orca 本身没有开机自启选项，因此本次构建不添加快捷方式。
便携/Scoop 版不会注册 `orca://` 协议，也不会写入 Windows 用户 `PATH`（命令行请直接运行程序目录下的
`resources\bin\orca.exe`），Windows daemon host 运行时也保存在 `data\daemon-host`。内置检查更新识别
Scoop 后仅提示执行 `scoop update orca`；便携版则从 `portable-releases` 更新。许可证：MIT。

## 发布资产

安装包（`.zip`）、`SHA256SUMS.txt` 以及（许可证要求时）对应源码归档发布在 [portable-releases](https://github.com/iceblyte/portable-releases)。资产 tag 遵循 `<app>-v<version>` 格式，例如 `myfinder-device-battery-v1.4.3`。

## 许可证与溯源

每个 manifest 保留上游许可证。本 bucket 只分发许可证允许再分发的构建，并保留上游声明。对于 AGPL 许可的软件，对应源码归档必须与二进制一起发布；manifest 的 notes 中会指向该归档。
