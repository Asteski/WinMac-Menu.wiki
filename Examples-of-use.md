## Taskbar pin

![UgQ9d9Hd43](https://github.com/user-attachments/assets/c3aa4a6d-16e8-4888-814d-202cbdcbf38e)

Pin a shortcut to WinMac Menu executable, to create a dynamic context menu which shows folder content and/or custom options.
- create a shortcut of _executable_ with [target to custom INI file](https://github.com/Asteski/WinMac-Menu/wiki/CLI-usage#configuration-management)
- pin shortcut to Taskbar
- adjust menu positioning in _[Placement section](https://github.com/Asteski/WinMac-Menu/wiki/Placement-section)_ to be relative to mouse position

## Start Menu replacement

Use [_Open-Shell_](https://open-shell.github.io/Open-Shell-Menu/) to replace Start menu using _Control_ section (enable Show all settings to unhide it) in _Open-Shell Menu Settings_.

Depending on the taskbar alignment, adjust _[Placement section](https://github.com/Asteski/WinMac-Menu/wiki/Placement-section)_ in INI file:

### Start Button on the left:

    [Placement]
    PointerRelative=false
    Horizontal=left
    HOffset=10
    Vertical=bottom
    VOffset=10

### Start Button centered:
    [Placement]
    PointerRelative=false
    Horizontal=center
    HOffset=10
    Vertical=bottom
    VOffset=10

## Taskbar-integrated toolbar

![explorer_hh7LwJwIwZ](https://github.com/user-attachments/assets/13070ae8-9e99-4eb3-a47c-0dec11c5126d)

- create a shortcut of _executable_ with [target to custom INI file](https://github.com/Asteski/WinMac-Menu/wiki/CLI-usage#configuration-management)
- copy shortcut to _%USERPROFILE%\Favorites\Links_ or custom directory
- add toolbar from taskbar context menu
- move toolbar to the left and disable _Show title_
- adjust menu positioning in _[Placement section](https://github.com/Asteski/WinMac-Menu/wiki/Placement-section)_

Not supported in Windows 11 taskbar, because toolbar functionality was not added to modern taskbar. Although it's still possible on Win11 with 3rd party taskbars like _[StartAllBack](https://www.startallback.com/)_ or _[ExplorerPatcher](https://github.com/valinet/ExplorerPatcher)_.

## Keyboard shortcut

Use [_PowerToys Keyboard Manager_](https://learn.microsoft.com/en-us/windows/powertoys/keyboard-manager) to remap the shortcut to point to an executable:
- select action _Run program_
- define path to custom INI file with _Args_ field if needed

By adjusting _[Placement section](https://github.com/Asteski/WinMac-Menu/wiki/Placement-section)_, you can either configure it to show on any place on the screen, or right under mouse cursor (set _HOffset_ and _VOffset_ to 0, and set _PointerRelative=true_).

## Hot corners

Use apps like _[WinXCorners](https://github.com/vhanla/winxcorners)_ or _[HotCornersWin](https://github.com/flexits/HotCornersWin)_ to assign executable to specific screen corner.