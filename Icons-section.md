### Overview
Key | Description
----|------------
DefaultIcon | Optional path to a .ico used when an item has no explicit icon and (for folders) system folder icon isn’t used.
DefaultIconLight | Optional path to a .ico used for light theme OS mode.
DefaultIconDark | Optional path to a .ico used for dark theme OS mode.
IconN | `IconN` maps to `ItemN` if the item itself doesn’t define an icon path.

Experimental Flags Recap
- inline, inlineopen, notitle/noheader (removable without schema changes)

### Icon Precedence
For each menu item / popup root (theme-aware):
1. Explicit per-item theme override: [IconsDark]/[IconsLight] (current theme wins)
2. Else explicit per-item generic: fifth field on ItemN or [Icons] mapping
3. Folders only, when ShowFolderIcons=true: use system folder icon (overrides defaults)
4. Else default icon theme override: DefaultIconDark/DefaultIconLight (current theme)
5. Else default icon generic: DefaultIcon
6. Else none

### Icon Sources (.ico or DLL/EXE resources)
You can now reference icons embedded in modules (DLL/EXE) using a comma + index syntax:

Examples:
```
Item5=Control Panel|FILE|control.exe||shell32.dll,21
Item6=Downloads|FOLDER|%USERPROFILE%\Downloads|submenu|imageres.dll,184
DefaultIcon=shell32.dll,167
DefaultIconLight=imageres.dll,3
DefaultIconDark=shell32.dll,167
```

Rules:
- Syntax: `<modulePath>,<index>` where modulePath ends in `.dll` or `.exe`.
- If the module path has no backslashes (e.g. `shell32.dll`), the System32 directory is assumed.
- Environment variables in the module path are expanded.
- Index can be positive or negative (negative values refer to resource IDs as understood by `ExtractIconExW`).
- When no comma is present the path is treated as a normal `.ico` file (existing behavior).
- Small (16x16) icons are extracted; large variant (if any) is discarded.
- Fallback: if extraction fails the loader attempts to treat the full string as a direct `.ico` path.

Recent submenu root & Power menu root follow: per-item icon > DefaultIcon. The optional "Clear Recent Items" command (when `RecentShowCleanItems=true`) has no icon.

### Theme-specific per-item icons
You can provide different icons per theme without changing `ItemN` lines using optional sections:

```
[IconsLight]
Icon1=C:\Icons\light\app.ico
Icon2=shell32.dll,46

[IconsDark]
Icon1=C:\Icons\dark\app.ico
Icon2=shell32.dll,47
```

Notes:
- Keys map by index: `IconN` corresponds to `ItemN` in the [Menu] section.
- Values accept the same sources as regular icons: `.ico` or `module.dll,index`.
- Environment variables expand in these paths as well.