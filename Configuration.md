# Configuration

[Home](Home) · [Appearance](Appearance) · [Command-line interface](Command-Line-Interface)

Use Settings for everyday editing or edit the INI directly for advanced options. This reference describes the current **1.1.0** configuration.

## Configuration files and saving

The app uses an explicit `--config` path first, an existing `config.ini` beside the EXE second, or `%LOCALAPPDATA%\WinMac\Menu\config.ini` otherwise. Relative custom paths resolve beside the EXE. Missing files are created; a custom parent directory must already exist and be writable.

- **Apply** saves changes and keeps Settings open.
- **Save & Close** saves and closes Settings. Some changes can restart the session.
- **Cancel** discards changes not already applied.
- If another editor changes the file while Settings is open, saving asks before overwriting the newer file. Decline, close Settings, and reload the session to read those changes first.

After editing an INI externally, use **Reload** in the tray menu or `--reload <PID>`. Back up a working INI before larger changes.

> [!NOTE]
> Tables show **defaults when a key is absent**. Freshly generated INIs explicitly set some different values; those differences are called out below. Existing configurations are not reset on upgrade.

## INI syntax

```ini
; Put comments on separate lines.
[General]
ShowTrayIcon=true

[Menu]
Item1=Documents|FOLDER_SUBMENU|%USERPROFILE%\Documents
Item2=Settings|SETTINGS
```

Use `true` / `false` for boolean options and the exact tokens shown for other values. Keep comments on separate `;` lines; do not rely on inline comments or duplicate keys. Unknown settings do not create new features.

Environment variables expand in menu labels, targets, parameters, and icon paths. A literal `|` separates menu fields; there is no documented escape syntax for embedding it in a field.

## General section

| Key | Values / default | Purpose |
|---|---|---|
| `RunInBackground` | Boolean; `true` | Keep the session running after the menu closes |
| `ShowOnLaunch` | Boolean; `true` | Open the menu on initial launch; fresh INIs set `false` |
| `ShowTrayIcon` | Boolean; `true` | Show the session's tray icon |
| `StartOnLogin` | Boolean; `false` | Run at startup; see [installation behavior](Installation#run-at-startup) |
| `MonochromeTrayIcon` | Boolean; `false` | Use the theme-sensitive tray icon |
| `TrayIcon`, `TrayIconLight`, `TrayIconDark` | Icon paths; empty | Custom tray icon sources |
| `FolderSubmenuDepth` | `0`–`4`; `2` | Limit nested folder submenu depth |
| `FolderSubmenuOpen` | `single` / `double`; `single` | Folder-opening interaction in generated submenus |
| `FolderShowOpenEntry` | Boolean; `true` | Show the automatic Open-folder entry in single-click mode |
| `MaxItems` | Integer; `40` | Folder listing page size before More Items |
| `ShowHidden` | Boolean; `false` | Include hidden filesystem entries |
| `ShowDotfiles` | `false`, `true`, `filesonly`, `foldersonly`; `false` | Include dot-prefixed files and/or folders |
| `ShowFileExtensions` | Boolean; `true` | Show extensions in generated file labels |
| `ShowIcons` | `all`, `files`, `folders`, `false`; disabled if no setting or legacy fallback | Global icon mode; fresh INIs use `all` |
| `HideIconsInRootMenu` | Boolean; `false` | Hide icons only in the main menu |
| `KeepMenuOpenAfterContextAction` | Boolean; `false` | Keep or reopen the launcher after a shell context action |
| `LogConfig` | `off`, `basic`, `verbose`; `off` | Configuration diagnostics |
| `LogFolder` | Folder path; executable directory | Destination for native config logs |

Hidden attributes and dot prefixes are separate filters. An entry must pass both filters to appear.

See [Appearance](Appearance) for icons and [Logging details](Logging-details) for diagnostics. `MenuWidth` is a build-dependent older modern-menu override, not the current WinUI width control; prefer the current display-aware layout.

## Placement section

| Key | Values / default | Purpose |
|---|---|---|
| `PointerRelative` | Boolean; `true` | Anchor near the pointer rather than a fixed edge |
| `Monitor` | Display device name; empty | Select a display; empty means the display containing the pointer |
| `Horizontal` | `left`, `center`, `right`; `left` | Horizontal anchor for fixed placement |
| `Vertical` | `top`, `center`, `bottom`; `top` | Vertical anchor for fixed placement |
| `HOffset` | Integer; `12` | Horizontal offset |
| `VOffset` | Integer; `12` | Vertical offset |
| `IgnoreOffsetWhenRelative` | `false`, `true`, `hoffset`, `voffset`; `true` | Ignore neither, both, only horizontal, or only vertical offset near the pointer |
| `IgnoreOffsetWhenCentered` | `false`, `true`, `hoffset`, `voffset`; `false` | Native placement: suppress offsets on centered axes |

Choose a monitor from **Settings → Placement** rather than guessing its device identifier. **All displays** means placement follows the display containing the pointer; it does not open a menu on every screen. A missing selected display falls back to the pointer's display.

Pointer-relative positioning is constrained to the selected display. With a fixed display and the pointer elsewhere, the anchor is moved into that display's work area.

```ini
[Placement]
PointerRelative=true
IgnoreOffsetWhenRelative=false
HOffset=12
VOffset=12
```

For fixed placement, set `PointerRelative=false`. Alignment uses the display's work area, and Windows can adjust the popup to keep it visible. Native and WinUI anchoring differ around bottom/right edges and centered offsets; tune the result in your selected theme. In WinUI, fixed offsets are added to the anchor, so negative values move left/up.

## Menu section

```text
ItemN=Label|TYPE|Target|Parameters|Icon
```

Use `Item1` through `Item64`. Numbers determine order; gaps are allowed. Optional trailing fields can be omitted. `IconN` mappings retain the same number even with gaps.

| Type | Result | Example |
|---|---|---|
| `URI` | Open a URI, shell target, or executable name through Windows | `Item1=Settings|URI|ms-settings:` |
| `FILE` | Open a file or program | `Item2=Notes|FILE|C:\Notes\todo.txt` |
| `CMD` | Pass arguments to Command Prompt | `Item3=Terminal|CMD|/k` |
| `FOLDER` | Open a folder; parameters can change expansion | `Item4=Documents|FOLDER|%USERPROFILE%\Documents` |
| `FOLDER_SUBMENU` | Browse a folder's contents | `Item5=Downloads|FOLDER_SUBMENU|%USERPROFILE%\Downloads` |
| `CATEGORY` / `CAT` | Category heading | `Item6=Work|CATEGORY` |
| `SEPARATOR` | Divider | `Item7=---` |
| `RECENT` / `RECENT_SUBMENU` | Windows Recent Items | `Item8=Recent Items|RECENT` |
| `TASKKILL` | End task submenu | `Item9=End task|TASKKILL` |
| `THISPC` | This PC shell items | `Item10=This PC|THISPC` |
| `HOME` | User-profile items | `Item11=Home|HOME` |
| `SETTINGS` | Open WinMac Menu Settings | `Item12=Settings|SETTINGS` |
| `POWER_MENU` | Grouped power actions | `Item13=Power|POWER_MENU` |

Standalone power types: `POWER_SLEEP`, `POWER_HIBERNATE`, `POWER_SHUTDOWN`, `POWER_RESTART`, `POWER_BOOT_MENU`, `POWER_LOCK`, and `POWER_LOGOFF`.

`URI` is not limited to web addresses. For a program that is not discoverable by Windows, use its full path. Keep fields tight around `|` separators. For `CMD`, include `/c` to run and close or `/k` to run and keep the console open; when the Parameters field is nonempty, it supplies the Command Prompt arguments instead of Target.

### Folder expansion

Put the expansion mode in the fourth field:

| Parameters | Result |
|---|---|
| `submenu` | Expand as a submenu |
| `link` | Open the folder directly |
| `inline` | Heading followed by folder contents in the main menu |
| `inlineopen` | Clickable folder heading followed by contents |
| `inline notitle` | Contents without a heading |

```ini
[Menu]
Item1=Projects|FOLDER|%USERPROFILE%\Code|inlineopen
Item2=Scripts|FOLDER|%USERPROFILE%\Scripts|inline notitle
Item3=---
Item4=Settings|SETTINGS
```

`noheader` is an alias for `notitle`; older combined `inlinenotitle` values are recognized. Subfolders expand lazily, subject to filters and depth. Insert your own separators where needed.

### Icons sections

`[Icons] IconN` maps to `ItemN`. `[IconsLight]` and `[IconsDark]` provide theme overrides. `DefaultIcon`, `DefaultIconLight`, and `DefaultIconDark` supply defaults in `[Icons]`; equivalent values in `[General]` take precedence. See [Appearance](Appearance#set-individual-icons) for formats and examples.

## Sorting section

| Key | Values | Default |
|---|---|---|
| `SortBy` | `name`, `date_modified`, `date_created`, `size`, `type` | `name` |
| `SortDirection` | `ascending`, `descending` | `ascending` |
| `FoldersFirst` | `true` / `folders`, `files`, `false` | Folders first |

Sorting controls generated folder entries, not your manually numbered menu items.

## Controls section

Controls need a running background session. Each trigger below accepts `true` or `false`.

| Trigger | Default when absent | Action |
|---|---|---|
| `WindowsKey` | `false` | Windows key |
| `ShiftWindowsKey` | `false` | Shift + Windows key |
| `WindowsKeyX` | `false` | Windows + X |
| `LeftClick` / `RightClick` | `false` | Start-button click |
| `MiddleClick` | `true` | Start-button middle-click |
| `ShiftLeftClick` / `ShiftRightClick` | `false` | Shift + Start-button click |
| `ShiftMiddleClick` | `false` | Shift + middle-click; fresh INIs set `true` |

| Other key | Values / default | Purpose |
|---|---|---|
| `ShowSettingsItem` | `disabled`, `shift`, `winx`, `rightclick`, `middleclick`, `always`; `disabled` | Automatically show Settings for the chosen opening trigger; fresh INIs use `shift` |
| `IgnoreTriggersWhenFullscreen` | Boolean; `false` | Suppress triggers for fullscreen applications |
| `FullscreenExclusionList` | Comma-separated executable filenames | Exempt listed applications from fullscreen suppression |
| `LegacyStartButtonDetection` | Boolean; `false` on Windows 11, `true` on older Windows | Use native Start-child-window detection |

A manually added `SETTINGS` item is separate from automatic `ShowSettingsItem` visibility. Prefer `[Controls]` for new INIs; older singular `[Control]` action settings are compatibility behavior.

Advanced `StartClickWidth`, `StartClickHeight`, `StartClickOffsetX`, and `StartClickOffsetY` are described in [Troubleshooting](Troubleshooting#advanced-start-button-click-area).

## Appearance section

| Key | Values | Default |
|---|---|---|
| `ThemeStyle` | `0` native, `1` WinUI | OS-dependent when absent |
| `TouchMode` | Boolean | `false` |
| `ShowThumbnails` | Boolean | `false` |

See [Appearance](Appearance) for examples, helper requirements, and older options.

## RecentItems section

| Key | Values / default | Purpose |
|---|---|---|
| `RecentLabel` | `filename` / `fullpath`; `fullpath` | How recent targets are labeled |
| `RecentMax` | Integer; `12` | Maximum displayed recent entries |
| `RecentShowCleanItems` | Boolean; `true` | Offer Clear Recent Items |
| `RecentShowExtensions` | Boolean; `true` | Native recent-label extension setting; see theme differences below |
| `SeparateItems` | Boolean; `true` | Group folders and files separately |
| `RecentHideProtocolShortcuts` | Boolean; `true` | Filter protocol-style shortcuts |

Recent Items uses Windows' Recent shortcuts; broken or missing filesystem targets can be omitted. In native menus, either the global or recent-specific extension setting can hide extensions in recent filename labels. In WinUI, an explicit General extension setting takes priority; the recent-specific setting is a fallback when General extension settings are absent. Dot-prefixed filenames retain their names rather than being reduced to an empty label.

Clearing the list removes Recent shortcuts, not original documents. It affects Windows' shared Recent folder, not just this configuration.

## TaskKill section

| Key | Default when absent | Purpose |
|---|---|---|
| `TaskKillMax` | `10` | Maximum entries; fresh INIs set `24` |
| `TaskKillIgnoreSystem` | `false` | Filter system processes; fresh INIs set `true` |
| `TaskKillListWindows` | `false` | List windows rather than only process entries |
| `TaskKillAllDesktops` | `false` | Include other virtual desktops; fresh INIs set `true` |
| `TaskKillShowProcessIds` | `true` | Include process IDs |
| `TaskKillExcludes` | Empty | Comma-separated exclusion names |

Use process names or executable names, such as `notepad` or `notepad.exe`, for exclusions. End task can discard unsaved work. Permissions and protected-process restrictions still apply.

## Power section

| Key | Default | Purpose |
|---|---|---|
| `Sleep`, `Hibernate`, `Shutdown`, `Restart`, `BootMenu`, `Lock`, `Logoff` | `1` | Include the action in `POWER_MENU`; set `0` to omit |
| `AskForConfirmation` | `false` | Prompt before executing a power action |

```ini
[Power]
BootMenu=1
Hibernate=0
AskForConfirmation=true

[Menu]
Item1=Power|POWER_MENU
Item2=Boot menu|POWER_BOOT_MENU
```

**Boot menu restarts Windows into advanced startup** using `shutdown.exe /r /o /t 0`; it does not open firmware setup directly. Save your work before using it.

Inclusion settings control the grouped Power menu. Remove a standalone power item from `[Menu]` if you do not want it displayed. Available sleep/hibernate behavior also depends on Windows and the device.

Settings presents Boot menu / Restart / Sleep, Hibernate / Shut down, and Lock / Sign out / Ask for confirmation in groups. Saves may omit inclusion keys for enabled actions; absence means included. Legacy `ExcludeSleep`, `ExcludeHibernate`, `ExcludeShutdown`, `ExcludeRestart`, `ExcludeLock`, and `ExcludeLogoff` can still exclude actions, so remove conflicting legacy values when migrating.

## ThisPC and Home sections

| Section | Key | Default when absent |
|---|---|---|
| `[ThisPC]` | `ThisPCAsSubmenu` | `false`; fresh INIs use `true` |
| `[ThisPC]` | `ThisPCItemsAsSubmenus` | `false` |
| `[Home]` | `HomeAsSubmenu` | `false`; fresh INIs use `true` |
| `[Home]` | `HomeItemsAsSubmenus` | `false` |

`AsSubmenu=true` groups the shell items beneath one menu entry; `false` expands them into the main menu. `ItemsAsSubmenus=true` lets child folders expand rather than only opening them. Item parameters can also alter expansion.

## Migrating older INIs

- Prefer `ShowIcons=all|files|folders|false` over separate `ShowFolderIcons` / `ShowFileIcons` switches. A recognized unified mode takes precedence.
- Prefer `ShowFileExtensions` and `RecentShowExtensions`. Old inverse `HideExtensions` / `RecentHideExtensions` keys are still read and can override newer choices in native menus; WinUI uses different fallback precedence. Remove conflicting aliases when migrating.
- Prefer `HideIconsInRootMenu=true` over `ShowIcons=other`.
- Prefer `ThemeStyle`, `TouchMode`, and `ShowThumbnails` over older appearance aliases.
- Use `LogFolder`, not the obsolete `LogFile` setting.
- `RecentShowIcons`, `TaskKillShowIcons`, `ThisPCShowIcons`, and `HomeShowIcons` are not current native configuration controls; use the unified icon mode.

Keep one intended value per setting and use Settings to verify the resulting behavior after reloading.
