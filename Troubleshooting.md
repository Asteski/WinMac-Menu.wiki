# Troubleshooting

[Home](Home) · [Configuration](Configuration) · [Logging details](Logging-details)

Start by checking **About** for the version and Settings for the active INI. Multiple configurations can run at once, so confirm you are changing the session that shows the problem.

## The app starts but no menu appears

Fresh configurations use `ShowOnLaunch=false` and run in the background. Click the tray icon, look in the tray overflow, or launch the same configuration again.

If the tray icon is disabled, find the session and open Settings:

```powershell
.\WinMacMenu.exe --list
.\WinMacMenu.exe --settings 1234
```

Replace `1234` with the listed PID. Enable `ShowTrayIcon` or add an accessible trigger. For one-shot use, set `RunInBackground=false` and test the intended launch shortcut.

## My edits do not change the menu

1. Open the INI from the session's tray menu or use `--open-ini <PID>`.
2. Confirm its path matches the file you edited.
3. Save the file, then choose **Reload** or use `--reload <PID>`.
4. List sessions again if you need the new PID.

An existing config beside the EXE takes priority over the per-user default. A relative `--config` argument resolves beside the executable. Settings Apply writes changes immediately; Cancel does not undo an earlier Apply.

If Settings warns that the file changed on disk, decline the overwrite to preserve external edits, close Settings, reload, and reopen it before making further changes.

## Start-button clicks do not open the menu

- Keep `RunInBackground=true` and enable the intended click under `[Controls]`.
- Confirm you are clicking the actual Start button, not an adjacent taskbar area.
- On Windows 11's XAML taskbar, use `LegacyStartButtonDetection=false`.
- Check fullscreen suppression and competing input tools or sessions.
- Try the tray icon to establish whether the menu itself can open.

The app requires a detected Start button before intercepting a taskbar click. If discovery fails, the click passes through to Windows; the app does not treat the entire taskbar as Start.

Enable [verbose logging](Logging-details#diagnose-a-start-button-click) to inspect detection before changing the area manually.

### Advanced Start-button click area

These optional keys are intentionally absent from generated INIs and Settings. Add them to an existing `[Controls]` section only when automatic detection needs adjustment:

```ini
[Controls]
StartClickWidth=40
StartClickHeight=32
StartClickOffsetX=0
StartClickOffsetY=0
```

The dimensions above are examples, not a preset calibrated to your screen.

| Key | Meaning |
|---|---|
| `StartClickWidth` | Positive width in physical pixels |
| `StartClickHeight` | Positive height in physical pixels |
| `StartClickOffsetX` | Horizontal displacement from detected Start top-left; negative moves left |
| `StartClickOffsetY` | Vertical displacement from detected Start top-left; negative moves up |

The override replaces the detected rectangle and is clipped to the taskbar. It follows the detected button when it moves and cannot operate without a detected Start button. Right and bottom edges are exclusive. All configured mouse buttons and Shift variants share the area; keyboard triggers are unaffected.

Both dimensions must be present and positive. Missing offsets mean zero. Malformed or out-of-range signed 32-bit integers disable the override. Coordinate overflow falls back to automatic bounds for that click; a valid rectangle wholly outside the taskbar accepts no clicks.

Reload after editing. Remove either dimension to restore automatic bounds. Ordinary Settings saves preserve these hidden keys. Legacy detection still requires a native Start child window.

## Windows-key behavior is unexpected

Check `WindowsKey`, `ShiftWindowsKey`, and `WindowsKeyX` separately. Built-in Windows-key handling is intended to preserve ordinary Windows-key combinations while supporting the enabled menu triggers.

Test with only one menu session and one shortcut owner. An external remapper, shell replacement, or another instance can compete for the same key. Also check `IgnoreTriggersWhenFullscreen`.

## The menu is on the wrong display

Open **Settings → Placement** and check the display selector. **All displays** follows the pointer's display; it does not always mean the primary monitor.

Choose a specific connected display for fixed placement there. A disconnected display falls back to the pointer's display. If a stored display becomes unavailable after a hardware change, reselect it in Settings.

With `PointerRelative=true`, a fixed display constrains the cursor anchor to that display. Disable pointer-relative placement if you want a predictable corner or center anchor.

## Offsets seem to do nothing

`IgnoreOffsetWhenRelative=true` is the default. Set it to `false` to apply both offsets near the pointer, or choose `hoffset` / `voffset` to ignore only one axis.

For fixed placement, use the actual keys `Horizontal` and `Vertical`. `HPlacement` and `VPlacement` are not current INI keys. Menus can be moved back into view at screen edges, and native/WinUI anchor behavior differs. Test with your selected theme before fine-tuning.

## A folder is empty or incomplete

- Confirm the path exists and the user can read it.
- Check `ShowHidden` and `ShowDotfiles`; these are separate filters.
- Check `FolderSubmenuDepth` and look for **More Items** when the page limit is reached.
- For WinUI, allow a **(Loading...)** entry to finish; dynamic lists can first show cached data.
- A native **(More items unavailable)** marker means enumeration stopped after its time budget. Open the folder in Explorer for the complete contents.

Slow, disconnected, or inaccessible network locations can delay filesystem calls. Partial-result handling does not guarantee a strict timeout for every underlying Windows operation.

## Icons or thumbnails are missing

Check the global `ShowIcons` mode and `HideIconsInRootMenu` first. An explicit icon path cannot override visibility being disabled.

Then verify the source path, module index/resource ID, or glyph. Prefer absolute icon paths or environment variables. For WinUI previews, enable `ShowThumbnails`; otherwise file-type icons are used. See [Appearance](Appearance).

Older separate icon switches may be superseded by a unified `ShowIcons` value. Remove conflicting legacy settings when migrating.

## WinUI menus do not appear

Keep the full `winui3` folder from the matching package. Do not mix helper files from different architectures or releases. Inspect `%TEMP%\WinMacMenuWinUI3.log` for errors.

Try native Theme (`ThemeStyle=0`) to help isolate a helper issue. The native launcher attempts fallback if it cannot launch the helper, but a later helper failure can still require a session reload.

## Recent Items or End task looks stale

WinUI caches lists and refreshes them in the background. Give the list time to refresh or reopen the menu. Recent Items depends on shortcuts maintained by Windows; missing targets can be omitted.

For End task, check `TaskKillMax`, exclusions, virtual-desktop scope, and system-process filtering. Elevated or protected processes can require additional permissions or refuse termination.

## Run at startup will not stay enabled

For MSIX, inspect **Windows Settings → Apps → Startup** or Task Manager. A user/policy-disabled package startup task cannot be forcibly re-enabled by the app.

For unpackaged copies, startup uses one current-user `WinMac Menu` Run entry. Another session can replace or remove it. Verify the saved INI still exists. See [Installation](Installation#run-at-startup).

## Update checking fails

The on-demand check needs access to GitHub. Network failures, unavailable releases, rate limits, and unrecognized version tags can prevent a result. Open the project's releases page manually and compare versions; the app does not automatically install anything.

## Report a reproducible problem

Include the app version, architecture, installation type, menu theme, Windows version, reproduction steps, and expected result. For placement/input issues, describe displays, scaling, taskbar position, and input-related tools. Add a minimal INI and relevant [logs](Logging-details), with personal paths and arguments reviewed before sharing.
