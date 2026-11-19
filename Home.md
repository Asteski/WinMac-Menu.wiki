# WinMac Menu

A customizable launcher for Windows: open apps, browse folders, revisit recent files, manage running tasks, and access power actions from one menu.

This wiki describes **version 1.1.0**, including the changes made on **19 November 2026**. Check your installed version in **About**; older builds may not support every option here.

## Find your way

| I want to… | Read |
|---|---|
| Install, update, or move the app | [Installation](Installation) |
| Change styles, icons, or thumbnails | [Appearance](Appearance) |
| Edit menu items and settings | [Configuration](Configuration) |
| Build a Start-button menu or project launcher | [Use cases](Use-cases) |
| Manage sessions from a terminal | [Command-line interface](Command-Line-Interface) |
| Resolve a problem | [Troubleshooting](Troubleshooting) |
| Capture diagnostics | [Logging details](Logging-details) |

## Your first menu

1. Install the matching **x64** or **ARM64** package, or extract the complete portable ZIP.
2. Launch **WinMacMenu.exe**. A fresh configuration runs in the background and shows a tray icon; the menu does not open automatically on first launch.
3. Click the tray icon to show the menu. Right-click it and choose **Settings** to customize the app.
4. Select **Apply** to save while keeping Settings open, or **Save & Close** when finished.

The default controls also open the menu with a **middle-click on the Start button**. Windows-key and other Start-button triggers can be enabled in Settings.

> [!TIP]
> If Windows hides the tray icon, look in the tray overflow. Launching the same configuration again also toggles its menu.

## Make it yours

- Choose the native Windows menu or the WinUI menu in **Settings → General → Theme**.
- Add apps, commands, folders, categories, separators, and built-in items.
- Browse a folder in a submenu or expand its contents directly into the main menu.
- Position the menu near the pointer or at a fixed edge or corner. Placement now includes a display selector.
- Enable **Run at startup** to make the menu available after signing in.

See [Use cases](Use-cases) for examples and [Configuration](Configuration) for the INI reference.

## Where settings live

The app chooses its configuration in this order:

1. The file passed with `--config`.
2. An existing `config.ini` beside `WinMacMenu.exe`.
3. `%LOCALAPPDATA%\WinMac\Menu\config.ini`.

A missing file is created with defaults. For a custom path, create its parent folder first. Relative `--config` paths resolve beside the executable.

```powershell
.\WinMacMenu.exe
.\WinMacMenu.exe --config "C:\Menus\work.ini"
```

Each configuration can have its own running session, tray icon, placement, and menu. Launching the same configuration again toggles its existing menu.

## What's new in the current build

- **Display selection:** choose a display or use the display containing the pointer.
- **Boot menu:** restart into Windows advanced startup from a standalone item or the Power menu.
- **Placement:** new configurations use 12-pixel offsets. Pointer-relative offsets remain ignored unless enabled.
- **Installation:** per-user and all-user Setup, portable ZIP, and MSIX packaging.
- **Startup:** MSIX uses a Windows package startup task; unpackaged copies use a current-user Run entry.
- **Settings:** saving detects an INI changed on disk while Settings was open and asks before overwriting it.
- **Dynamic lists:** WinUI refreshes lists in the background; slow native folder listings can show partial results.

## Privacy and system integration

**Check for updates** contacts GitHub on demand. It compares versions and offers to open the releases page; it does not automatically download or install updates.

The app reads configuration, folder contents, shell information, and recent-item shortcuts to build your menu. Configured commands and network folders can perform their own network activity. Diagnostic logs can contain paths and command arguments.

Input handling supports enabled keyboard and Start-button triggers. Dismissal hooks are used while menus are open; Windows-key handling can remain active while the app runs in the background.

Clearing Recent Items removes shortcuts from Windows' Recent folder, not original documents. Power and End task actions affect the system or running applications; enable power confirmation if you want a prompt.
