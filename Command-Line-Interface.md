# Command-line interface

[Home](Home) · [Configuration](Configuration) · [Use cases](Use-cases)

Use the CLI to launch a configuration, inspect sessions, or control an existing session. Commands below use PowerShell from the application folder.

## Command reference

| Command | Short form | Purpose |
|---|---|---|
| `--help` | `-h`, `/?` | Show help |
| `--config "path"` | — | Select the INI for a launched session |
| `--list` | `-l` | List running sessions |
| `--output list` | — | Detailed list output; the default |
| `--output table` | — | Compact table output for `--list` |
| `--reload <PID>` | `-r <PID>` | Restart a session using its configuration |
| `--shutdown <PID>` | `-k <PID>` | Close a session |
| `--settings <PID>` | `-s <PID>` | Open that session's Settings |
| `--open-ini <PID>` | `-o <PID>` | Open that session's INI in its associated editor |

Replace `<PID>` with the numeric ID returned by `--list`. Use the main **WinMacMenu.exe**, not the WinUI helper executable.

## Launch or toggle a menu

```powershell
.\WinMacMenu.exe
.\WinMacMenu.exe --config "C:\Menus\work.ini"
.\WinMacMenu.exe --config "personal.ini"
```

Relative paths such as `personal.ini` resolve beside `WinMacMenu.exe`, not relative to the terminal's current directory. Quote paths containing spaces. Create parent folders before choosing a new custom INI path.

Without `--config`, the app uses an existing config beside the EXE or its per-user default; see [configuration selection](Home#where-settings-live).

Launching a configuration already running signals that session to toggle its menu. Different configuration paths can run as separate sessions.

## Inspect sessions

```powershell
.\WinMacMenu.exe --list
.\WinMacMenu.exe --list --output table
```

Detailed output contains the window title, PID, configuration filename and path, ShowOnLaunch, and ShowTrayIcon. For example:

```text
Window Title: WinMacMenu::work
PID: 1234
Config File: work.ini
Config Path: C:\Menus\work.ini
ShowOnLaunch: false
ShowTrayIcon: true
```

This is illustrative output; PIDs and titles vary. The table begins with **Window Title**, followed by PID. Long table fields are truncated, so use list output for full paths. If no sessions are found, the command returns successfully without output.

`--list` enumerates sessions; adding `--config` does not filter the result to that file. PID-based commands select their target by PID.

## Manage a session

```powershell
# Find the session first.
.\WinMacMenu.exe -l

# Replace 1234 with its current PID.
.\WinMacMenu.exe -s 1234
.\WinMacMenu.exe -o 1234
.\WinMacMenu.exe -r 1234
```

Reload restarts the session with the same configuration and suppresses its initial ShowOnLaunch behavior. The replacement has a new PID; list sessions again before another command.

To close a session:

```powershell
.\WinMacMenu.exe -k 1234
```

## Run multiple configurations

```powershell
.\WinMacMenu.exe --config "C:\Menus\work.ini"
.\WinMacMenu.exe --config "C:\Menus\personal.ini"
.\WinMacMenu.exe -l --output table
```

Use distinct names so tray tooltips and Settings titles are easy to recognize. Give sessions distinct triggers where practical; competing sessions can intercept the same input.

For unpackaged copies, Run at startup uses one current-user entry. See [startup behavior](Installation#run-at-startup) before enabling it in several configurations.

## PowerShell automation

First run `--list` and copy the PIDs you intend to reload. This example waits for each control command and checks its exit code. It avoids PowerShell's reserved `$PID` variable.

```powershell
$menuExe = 'C:\Tools\WinMacMenu\WinMacMenu.exe'
$sessionIds = @(1234, 5678) # Replace with the PIDs you selected.

foreach ($sessionPid in $sessionIds) {
    Write-Host "Reloading session $sessionPid"
    $request = Start-Process -FilePath $menuExe `
        -ArgumentList @('--reload', [string]$sessionPid) `
        -NoNewWindow -Wait -PassThru
    if ($request.ExitCode -ne 0) {
        Write-Warning "Could not request reload for session $sessionPid"
    }
}
```

Update `$menuExe` to your installation path. A session may close between listing and sending a command; handle failures in unattended scripts.

The current CLI attaches to a console and reopens its output there. Do not rely on capturing `--list` through a PowerShell pipeline or redirecting it to a file. Its table is intended for reading, not as a stable machine-readable format.

## Results and errors

| Exit code | Meaning |
|---|---|
| `0` | Command completed successfully |
| `1` | Parsing or operation error, such as an invalid argument or missing session |

A successful control command means the request was sent; it does not guarantee that a replacement session is ready or an editor has opened. Inspect `--list` or the UI when your workflow needs confirmation.

If the target is elevated, use a terminal with appropriate permissions. See [Troubleshooting](Troubleshooting) when a session cannot be found or controlled.
