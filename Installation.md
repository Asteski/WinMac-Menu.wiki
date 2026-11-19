# Installation

[Home](Home) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting)

Choose **x64** for Intel/AMD PCs or **ARM64** for Windows on Arm. Obtain matching packages from [GitHub releases](https://github.com/Asteski/WinMac-Menu/releases).

## Choose a package

| Format | Best for | Default configuration |
|---|---|---|
| Setup EXE — Just me | Your Windows account | `%LOCALAPPDATA%\WinMac\Menu\config.ini` |
| Setup EXE — Everyone | App files available to all users; requires administrator permission | Each user's own default configuration |
| Portable ZIP | A complete copy in a folder you control | Supplied `config.ini` beside the EXE |
| MSIX | Windows-managed per-user installation | Per-user configuration through the packaged app |

The current Setup uses NSIS. Uninstall an older Inno Setup installation before switching installer types; back up your INIs first.

## Setup EXE

1. Run the installer for your architecture.
2. Choose **Just me** or **Everyone**, then your shortcut preferences.
3. Finish installation. Launching at the end is optional; the app remains closed by default.
4. Start WinMac Menu and open Settings from its tray icon.

Just me normally installs under `%LOCALAPPDATA%\WinMac\Menu`; Everyone normally installs under `%ProgramFiles%\WinMac\Menu`.

Setup supports upgrade and repair, preserves existing settings and custom INIs, and retains shortcut choices during upgrades.

## Portable ZIP

1. Extract the entire archive into a writable folder.
2. Keep `WinMacMenu.exe`, `config.ini`, and the complete `winui3` folder together.
3. Run `WinMacMenu.exe`.

Do not copy only the main executable when you want WinUI menus. An existing config beside the executable takes priority over the per-user default.

## MSIX

MSIX installs per user; Windows manages the package. Locally built packages must be signed with a certificate trusted by the device before installation. The packaging script does not change certificate trust.

The package launches the native app and includes its WinUI helper. **Run at startup** controls the package's `WinMacMenuStartup` task, disabled by default. Manage it in the app, **Windows Settings → Apps → Startup**, or Task Manager.

If startup was disabled by you or an administrator, change it in Windows Settings where permitted. The app cannot override that decision.

## Run at startup

| Installation | Mechanism |
|---|---|
| Setup EXE / portable | `HKCU\Software\Microsoft\Windows\CurrentVersion\Run`, value `WinMac Menu` |
| MSIX | Windows package startup task |

For unpackaged copies, the startup command preserves the configuration path. There is one current-user Run value: enabling startup from another session replaces that entry. MSIX startup is package-wide and launches the package's normal entry point.

## Update

1. Open Settings and select **Check for updates**.
2. If a newer stable release is found, open the offered GitHub releases page.
3. Download the appropriate package and update your installation.

The check compares the executable version with the latest public stable GitHub release. Prereleases are not offered. A connection or rate-limit error means the check could not finish.

For a portable update, exit the session, back up your INIs, replace app and helper files, and retain your configuration. Avoid replacing a customized INI with the archive's default.

## Uninstall

Use Windows' installed-apps list or the Setup uninstaller.

The NSIS uninstaller removes its recorded app files and shortcuts. By default, it also removes the current user's default `config.ini` and startup entry. Choose to keep configuration when offered, or use `/KEEP` for unattended removal. Other users' settings and unrelated files are not recursively deleted.

Keeping configuration does **not** keep startup registration. After reinstalling, launching with a saved enabled `StartOnLogin` setting can recreate it. Back up custom INIs before removal.

### Unattended options

| Setup option | Effect |
|---|---|
| `/S` | Silent installation |
| `/Machine` | Install for all users |
| `/RUN` | Launch after installation |
| `/HELP` or `/?` | Show help |

| Uninstall option | Effect |
|---|---|
| `/S` | Silent removal |
| `/KEEP` | Preserve current-user configuration |
| `/HELP` | Show help |
