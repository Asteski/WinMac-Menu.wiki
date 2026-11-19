# Use cases

[Home](Home) · [Configuration](Configuration) · [Appearance](Appearance)

These examples use current INI keys. Merge each section into your existing file rather than creating duplicate sections. Reload after editing the INI externally.

## A menu on the Start button

Enable only the triggers you want to replace. For example, use the Windows key and left-click while leaving right-click unchanged:

```ini
[General]
RunInBackground=true
ShowTrayIcon=true
ShowOnLaunch=false

[Controls]
WindowsKey=true
LeftClick=true
RightClick=false
ShowSettingsItem=shift
```

The app must remain running for its triggers to work. A Settings item can be added explicitly so it is always accessible:

```ini
[Menu]
Item1=Settings|SETTINGS
Item2=This PC|THISPC
Item3=Power|POWER_MENU
```

Use the Placement page to select a display. For a fixed bottom-left menu:

```ini
[Placement]
PointerRelative=false
Horizontal=left
Vertical=bottom
HOffset=12
VOffset=0
```

For a centered taskbar, change `Horizontal=center`. Menu placement is anchored within the display work area and may be adjusted to remain visible. Tune offsets for your chosen theme; native and WinUI edge behavior can differ.

If Start clicks do not work, see [Start-button troubleshooting](Troubleshooting#start-button-clicks-do-not-open-the-menu). An external Start-menu replacement is not required for the built-in triggers.

## A project launcher near the pointer

Create a dedicated `C:\Menus\work.ini` with frequently used folders and commands:

```ini
[General]
RunInBackground=true
ShowTrayIcon=true
ShowOnLaunch=true
ShowIcons=all

[Placement]
PointerRelative=true
IgnoreOffsetWhenRelative=true

[Menu]
Item1=Work|CATEGORY
Item2=Projects|FOLDER_SUBMENU|%USERPROFILE%\Code
Item3=Documents|FOLDER_SUBMENU|%USERPROFILE%\Documents
Item4=Notepad|URI|notepad
Item5=---
Item6=Settings|SETTINGS
```

Replace the Code folder if it does not exist. Launch it with:

```powershell
.\WinMacMenu.exe --config "C:\Menus\work.ini"
```

Launching that same command again toggles the existing menu. To leave a gap from the pointer, set `IgnoreOffsetWhenRelative=false` and add `HOffset=12` / `VOffset=12`.

## Show a folder directly in the main menu

```ini
[Menu]
Item1=Projects|FOLDER|%USERPROFILE%\Code|inlineopen
Item2=---
Item3=Scripts|FOLDER|%USERPROFILE%\Scripts|inline notitle
Item4=---
Item5=Settings|SETTINGS
```

`inlineopen` gives Projects a clickable heading followed by its contents. `inline notitle` shows Scripts contents without a heading. Both folders must exist; visibility filters, sorting, depth, and page size still apply.

Use `FOLDER_SUBMENU` instead when a large folder would crowd the main menu.

## Pin a configuration to the taskbar

1. Create a shortcut to `WinMacMenu.exe`.
2. Set its target to the quoted executable followed by the custom configuration argument:

```text
"C:\Tools\WinMacMenu\WinMacMenu.exe" --config "C:\Menus\work.ini"
```

3. Give the shortcut a recognizable name and icon, then pin it to the taskbar where supported.
4. Choose pointer-relative placement if you want the menu near the clicked shortcut.

Each shortcut can refer to a different INI. Shortcuts for the same INI control the same running session.

## A keyboard shortcut or hot corner

An external shortcut or hot-corner tool can run the same executable and arguments shown above. Configure its program field with the EXE path and its arguments field with `--config "C:\Menus\work.ini"`.

For the Windows key, Shift + Windows key, or Windows + X, use built-in Controls settings. Avoid assigning the same shortcut in multiple tools or sessions.

## A compact power menu

```ini
[Menu]
Item1=Power|POWER_MENU
Item2=Settings|SETTINGS

[Power]
Hibernate=0
BootMenu=0
AskForConfirmation=true
```

This keeps the remaining grouped actions and prompts before executing one. To add advanced startup as a separate entry:

```ini
[Menu]
Item1=Boot menu|POWER_BOOT_MENU
Item2=Settings|SETTINGS

[Power]
AskForConfirmation=true
```

Boot menu restarts Windows into advanced startup. It is not a direct firmware-settings shortcut. Save your work before using it.

## A menu on a chosen display

1. Open **Settings → Placement**.
2. Select the intended display by its label.
3. Disable pointer-relative placement for a fixed edge/corner, or keep it enabled for an anchor constrained to that display.
4. Apply and test with the pointer on each screen.

**All displays** follows the display containing the pointer. If a selected display is disconnected, placement falls back to the pointer's display. Revisit the selector after changing your display setup rather than manually guessing the stored device name.

## A taskbar toolbar

On a taskbar that supports folder toolbars, place shortcuts to your menu configurations inside a folder and use that folder as the toolbar source. Each shortcut can then open its own menu.

Toolbar availability depends on the Windows/taskbar implementation. Use a pinned shortcut when folder toolbars are unavailable. Configure third-party taskbar tools according to their own documentation.
