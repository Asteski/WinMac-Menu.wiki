# Appearance

[Home](Home) · [Configuration](Configuration) · [Use cases](Use-cases)

Choose the menu's appearance in **Settings → General → Theme**. Light and dark colors follow Windows' app theme.

## Menu styles

| Style | INI setting | What to expect |
|---|---|---|
| Native | `ThemeStyle=0` | Windows popup menus with standard menu behavior |
| WinUI | `ThemeStyle=1` | Modern flyout menus rendered by the included WinUI 3 helper |

```ini
[Appearance]
ThemeStyle=1
TouchMode=false
ShowThumbnails=false
```

Fresh app-generated configurations select WinUI on Windows 11 and native menus on older Windows. The current portable distribution explicitly includes a WinUI configuration. Existing INIs retain their selected style.

Keep the complete `winui3` folder with the main executable. The native launcher attempts to fall back to native menus if the helper cannot launch.

### Touch mode and thumbnails

- `TouchMode=true` uses larger WinUI menu rows for easier touch interaction.
- `ShowThumbnails=true` allows generated WinUI file entries to use previews where available.
- `ShowThumbnails=false` uses file-type icons instead of previews.

These options apply to WinUI. Global icon visibility still determines whether an icon or preview is shown.

## Choose which icons appear

```ini
[General]
ShowIcons=all
HideIconsInRootMenu=false
```

| `ShowIcons` value | Meaning |
|---|---|
| `all` | File and folder icons |
| `files` | File icons |
| `folders` | Folder icons |
| `false` | Disable icons |

Use `HideIconsInRootMenu=true` to hide main-menu icons while retaining the chosen mode inside submenus. Built-in action items can have their own icon behavior.

## Set individual icons

Use a menu item's fifth field or a matching `IconN` entry:

```ini
[Menu]
Item1=Notepad|URI|notepad||shell32.dll,1
Item2=Documents|FOLDER_SUBMENU|%USERPROFILE%\Documents

[Icons]
Icon2=shell32.dll,-235
```

| Source | Example |
|---|---|
| ICO file | `C:\Icons\editor.ico` |
| DLL/EXE icon index | `shell32.dll,21` |
| DLL/EXE resource ID | `shell32.dll,-167` |
| Segoe Fluent Icons hexadecimal glyph | `\uE713` |

A module name without a directory is resolved in the Windows system directory. Environment variables expand in icon paths. Resource indices and available glyphs can differ between Windows installations.

### Light and dark variants

```ini
[IconsLight]
Icon2=C:\Icons\folder-light.ico

[IconsDark]
Icon2=C:\Icons\folder-dark.ico
```

`Icon2` belongs to `Item2`, even when numbering has gaps. A theme-specific per-item icon takes priority over the generic icon. The fifth menu field takes priority over a generic `[Icons]` mapping.

For items without an explicit icon, set `DefaultIcon`, `DefaultIconLight`, and `DefaultIconDark` in `[Icons]`. Generated folders, shell items, and built-in actions may use their own system icons. Global visibility can hide an icon even when its source is valid.

## Tray icon

```ini
[General]
ShowTrayIcon=true
MonochromeTrayIcon=true
```

The monochrome icon adapts to the Windows theme. Supply custom tray icon paths with `TrayIcon`, `TrayIconLight`, and `TrayIconDark` in `[General]`.

A custom INI filename appears in the tray tooltip to distinguish sessions. Settings also identifies the active configuration.

## Dynamic menus

WinUI loads folder contents and dynamic lists asynchronously. A submenu can briefly show **(Loading...)** or cached contents while a fresh list is prepared. Recent Items, This PC, Home, and End task lists refresh as needed.

Menu widths are constrained to the selected display's available area. Long labels may be shortened. Open the containing folder or the item's shell context menu to inspect an entry further.

## Older appearance options

`LargeMenuIcons`, `LargeMenuAnimation`, `KeepLargeMenuHighlightTextColor`, and `LargeMenuHighlightFrame` belong to older large-menu behavior. They are not equivalents of WinUI Theme, Touch mode, or thumbnails. For a new configuration, use the current options above.
