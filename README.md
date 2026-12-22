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

BatteryHub quick start:

```powershell
scoop install iceblyte/batteryhub
scoop update batteryhub
scoop uninstall iceblyte/batteryhub
```

BatteryHub stores its settings and history in Scoop's persist folder (`persist\batteryhub\data`), creates its Start menu shortcut under `Scoop Apps`, and enables autostart through a Startup-folder shortcut rather than the registry.

## Available manifests

| Manifest | Description |
| --- | --- |
| `arke` | Arke 0.13.2, a fast GPU-rendered file explorer for Windows 10/11 x64 (portable build) |
| `argus` | Argus 0.8.0, a Windows task manager, for Windows 10/11 x64 (portable build) |
| `autosignbjmf` | 班级魔方自动签到 1.3.3 for Windows 10/11 x64 (tray resident, GPS check-in) |
| `batteryhub` | BatteryHub 1.1.5, taskbar battery levels for wireless mice, headsets, keyboards and controllers (Windows x64 portable build) |
| `bongocat` | BongoCat 2.4.1, a Live2D desktop companion (Windows x64 portable build) |
| `bongocat-c` | BongoCat C 1.15.0, the C/SDL3 Live2D desktop companion (Windows x64 portable build) |
| `myfinder-device-battery` | Portable offline build of MyFinder Device Battery 1.4.3 for Windows 10/11 x64 |
| `openidea` | OpenIDEA 0.1.60, an open-source IDE inspired by IntelliJ IDEA, for Windows x64 |
| `orca` | Orca 1.4.318, an agentic development environment (Electron desktop IDE), for Windows x64 (portable build) |
| `nexttodo` | NextTodo 1.0.970, a dependency-based task manager for Windows x64 (portable build) |

Scoop example for `autosignbjmf`:

```powershell
scoop install iceblyte/autosignbjmf
scoop update iceblyte/autosignbjmf
```

## Start Menu shortcut

The manifest's `shortcuts` entry lets Scoop create the Start Menu shortcut
`班级魔方自动签到.lnk`:

- per-user install: `%APPDATA%\Microsoft\Windows\Start Menu\Programs\Scoop Apps\`
- global install (`scoop install -g`): `%ProgramData%\Microsoft\Windows\Start Menu\Programs\Scoop Apps\`

It points at the `current` junction, so `scoop update` keeps it valid, and
`scoop uninstall` removes it. This is separate from the app's own autostart shortcut
in the `Startup` folder.

## Start at login (optional)

Scoop does not manage autostart entries. If you want the app to start with Windows,
create a shortcut in `shell:startup` that points to:

```text
%USERPROFILE%\scoop\apps\myfinder-device-battery\current\outputs\AtkMouseBattery.exe
```

Using the `current` junction keeps the shortcut valid after `scoop update`.
You can also disable it later from **Task Manager → Startup apps**.

`autosignbjmf` uses `persist: data`, so its configuration and logs live in
`%USERPROFILE%\scoop\persist\autosignbjmf\data` (or the custom Scoop root) and survive
`scoop update`. It manages its own Start Menu Startup shortcut on first run (enabled by
default, removable in Settings). The manifest's `pre_uninstall` removes that shortcut
when the app is uninstalled with Scoop.

`nexttodo` also uses `persist: data` (data at `%USERPROFILE%\scoop\persist\nexttodo\data`),
keeps its optional start-at-login shortcut in the Startup folder (never the registry; it is
enabled in Settings and removed by `pre_uninstall`), and exposes its bundled CLI as the
`nexttodo` shim through `bin`. Its built-in updater detects Scoop and points to
`scoop update nexttodo`.

`arke` uses `persist: data`, so settings, logs, caches and updates live in
`%USERPROFILE%\scoop\persist\arke\data` and survive `scoop update`. The manifest's `shortcuts`
entry creates the `Scoop Apps\Arke.lnk` Start menu shortcut. Start at login is optional and
implemented in Settings with a Startup folder shortcut (`Arke.lnk`, never the registry), which
`pre_uninstall` removes on uninstall. Its built-in update check detects Scoop and only points to
`scoop update arke`. The release assets include the AGPL-3.0 corresponding source archive.

`argus` uses `persist: data`, so settings, history, logs and update cache live in
`%USERPROFILE%\scoop\persist\argus\data` and survive `scoop update`. The manifest's `shortcuts`
entry creates the `Scoop Apps\Argus.lnk` Start menu shortcut. Start at login is optional and
implemented in Settings with a Startup folder shortcut (`Argus.lnk`, never the registry), which
`pre_uninstall` removes on uninstall. The privileged service, administrator run, task manager
replacement and kernel sensors are disabled and not promoted in portable/Scoop mode; manually
enabling them warns that they leave persistent traces outside the app folder. Its built-in update
check detects Scoop and only shows `scoop update argus`. The release assets include the
AGPL-3.0-or-later corresponding source archive.

`batteryhub` uses `persist: data`, so settings, battery history and the status snapshot live in
`%USERPROFILE%\scoop\persist\batteryhub\data` and survive `scoop update`. The manifest creates the
`Scoop Apps\BatteryHub.lnk` Start menu shortcut. Start with Windows is optional and uses the
`BatteryHub.lnk` shortcut in the Startup folder (never the registry); `pre_uninstall` removes it.
Its built-in update check detects Scoop and only shows `scoop update batteryhub`; portable copies
update from `portable-releases`. The release assets include the GPL-3.0-only corresponding source archive.

`bongocat` uses `persist: data`, so configuration, models, logs and update staging live in
`%USERPROFILE%\scoop\persist\bongocat\data` and survive `scoop update`. The manifest creates the
`Scoop Apps\BongoCat.lnk` Start menu shortcut. Start at login is optional and uses the
`BongoCat.lnk` shortcut in the Startup folder (never the registry); `pre_uninstall` removes it.
Its built-in update check detects Scoop and points to `scoop update bongocat`; portable copies
update from `portable-releases`. BongoCat shows an administrator prompt on first launch because
elevated windows do not send input to non-elevated apps: choose **Later** to keep the install
self-contained. The app itself writes no registry values, but enabling **Properties → Compatibility
→ Run this program as an administrator** makes Windows store a compatibility flag under
`HKCU\Software\Microsoft\Windows NT\CurrentVersion\AppCompatFlags\Layers` that survives
`scoop uninstall`; uncheck it to remove that trace.

`bongocat-c` behaves the same way for the C/SDL3 build: data is in
`%USERPROFILE%\scoop\persist\bongocat-c\data`, the Start menu shortcut is `Scoop Apps\BongoCat C.lnk`,
start at login uses `BongoCat C.lnk` in the Startup folder (removed by `pre_uninstall`), and the
built-in updater points Scoop installations to `scoop update bongocat-c`. The release assets include
the AGPL-3.0-only corresponding source archive. BongoCat C does not require administrator privileges
and shows no elevation prompt; manually running it as administrator keeps data in the persist folder.
Enabling a Compatibility "Run this program as an administrator" flag still creates the same
`AppCompatFlags\Layers` registry entry outside the app, so uncheck it for a clean uninstall.

`orca` uses `persist: data`, so the Electron user data, logs, crash dumps, update staging and the
`.orca` state directory live in `%USERPROFILE%\scoop\persist\orca\data` and survive
`scoop update`. The manifest's `shortcuts` entry creates the `Scoop Apps\Orca.lnk` Start menu
shortcut. Orca has no built-in start-at-login option, so this build adds no Startup shortcut.
Portable and Scoop builds do not register the `orca://` URL protocol, do not write the Windows
user `PATH` (run `resources\bin\orca.exe` from the app folder instead), and keep Windows daemon
host runtimes under `data\daemon-host`. Its built-in update check detects Scoop and only shows
`scoop update orca`; portable copies update from `portable-releases`. License: MIT.

## Release assets

Installers (`.zip`), `SHA256SUMS.txt` and the corresponding source archive are published in
[portable-releases](https://github.com/iceblyte/portable-releases). Asset tags follow the
pattern `<app>-v<version>`, for example `myfinder-device-battery-v1.4.3`.

## Licensing and provenance

Each manifest keeps the upstream license. This bucket only redistributes builds whose
license permits redistribution, with upstream notices preserved. For AGPL-licensed
software, the corresponding source archive must be published together with the binary
release; the manifest notes point to it.
