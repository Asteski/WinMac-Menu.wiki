# Logging details

[Home](Home) · [Troubleshooting](Troubleshooting) · [Configuration](Configuration)

WinMac Menu has two diagnostic outputs: the native application's optional configuration log and the WinUI helper's runtime log. They serve different purposes and use different locations.

## Enable native configuration logging

Add these keys to your existing `[General]` section, then reload the session:

```ini
[General]
LogConfig=verbose
LogFolder=%LOCALAPPDATA%\WinMac\Menu\Logs
```

Use an absolute path or an environment-variable path to a writable folder. The app attempts to create the folder. `LogFolder` is a directory, not a filename.

| Level | Accepted values | Output |
|---|---|---|
| Off | `off`, `0`, `false` | No configuration log output |
| Basic | `basic`, `1`, `true` | Configuration summary |
| Verbose | `verbose`, `2` | Summary plus menu-item details and Start-click diagnostics |

`[General]` is checked first for `LogConfig` and `LogFolder`. Each key falls back independently to `[Debug]` if its General value is empty. Unknown log levels disable output.

## Native log location and format

Files use this pattern:

```text
WinMacMenu_<configBase>_<yyMMdd-HHmm>.log
```

For example, loading `work.ini` at 14:35 on 19 November 2026 produces a name such as `WinMacMenu_work_261119-1435.log`.

- The timestamp uses local time when the configuration is loaded.
- Records append to the chosen file; loads in the same minute can share it.
- With no `LogFolder`, the executable directory is used. This may not be writable for installed or packaged copies, so set a per-user folder explicitly.
- Configuration text is UTF-8 without a BOM. Summary information is also sent to Windows' debugger output.
- Native configuration logs do not have the WinUI helper's size-based rotation. Remove old diagnostic files yourself when no longer needed.

The old `LogFile` setting is no longer the destination control. Replace it with `LogFolder`.

## Diagnose a Start-button click

With verbose logging enabled, click the unobscured taskbar near Start. `StartClick` records can include:

| Field | What it tells you |
|---|---|
| Click coordinates | Where the click occurred in physical screen pixels |
| Detection source | `UIA`, `MSAA`, `window`, `legacy-window`, or `none` |
| Detected rectangle | The bounds discovered for Start |
| Final rectangle | Bounds after an optional manual override and clipping |
| Acceptance | Whether the click fell inside the final area |

Clicks outside the taskbar or on covering windows can be rejected before discovery. A geometric match alone does not guarantee an action: the trigger must also be enabled, and fullscreen suppression can still block it.

See [advanced click-area settings](Troubleshooting#advanced-start-button-click-area) before adding an override.

## WinUI runtime log

The helper writes diagnostic breadcrumbs and exceptions to:

```text
%TEMP%\WinMacMenuWinUI3.log
%TEMP%\WinMacMenuWinUI3.log.old
```

It bounds record length and rotates the current log at approximately 1 MiB, retaining one previous file. This logging is separate from native `LogConfig`; setting `LogConfig=off` does not disable helper runtime diagnostics.

Look here for helper startup, flyout, or dynamic-list errors. A failure to write diagnostics is ignored so that logging does not interrupt the menu.

## Finish a diagnostic session

1. Reproduce the issue once with a known configuration.
2. Note the time, app version, architecture, theme, and exact steps.
3. Collect the corresponding native log and, for WinUI issues, the helper log and previous file if relevant.
4. Set `LogConfig=off` and reload.
5. Review the files before sharing them. Paths, usernames, labels, and command parameters may contain private information.

Extension-display rules and icon migration belong in [Configuration](Configuration), not in logging settings.
