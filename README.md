# Scoop Bucket

[English](README.md) | [简体中文](README.zh-CN.md)

Personal Scoop bucket for portable Windows applications that are built, repackaged or
patched in the companion [portable-releases](https://github.com/iceblyte/portable-releases)
repository.

## Repositories

- Scoop bucket (this repository): https://github.com/iceblyte/scoop-bucket
- Release assets and provenance: https://github.com/iceblyte/portable-releases

This repository is distribution-only: it contains Scoop manifests and validation, not
binaries or personal configuration.

## Usage

```powershell
scoop bucket add iceblyte https://github.com/iceblyte/scoop-bucket
scoop install iceblyte/myfinder-device-battery
```

Update or remove:

```powershell
scoop update iceblyte/myfinder-device-battery
scoop uninstall iceblyte/myfinder-device-battery
```

## Available manifests

| Manifest | Description |
| --- | --- |
| `myfinder-device-battery` | Portable offline build of MyFinder Device Battery 1.4.3 for Windows 10/11 x64 |

## Start at login (optional)

Scoop does not manage autostart entries. If you want the app to start with Windows,
create a shortcut in `shell:startup` that points to:

```text
%USERPROFILE%\scoop\apps\myfinder-device-battery\current\outputs\AtkMouseBattery.exe
```

Using the `current` junction keeps the shortcut valid after `scoop update`.
You can also disable it later from **Task Manager → Startup apps**.

## Release assets

Installers (`.zip`), `SHA256SUMS.txt` and the corresponding source archive are published in
[portable-releases](https://github.com/iceblyte/portable-releases). Asset tags follow the
pattern `<app>-v<version>`, for example `myfinder-device-battery-v1.4.3`.

## Licensing and provenance

Each manifest keeps the upstream license. This bucket only redistributes builds whose
license permits redistribution, with upstream notices preserved. For AGPL-licensed
software, the corresponding source archive must be published together with the binary
release; the manifest notes point to it.
