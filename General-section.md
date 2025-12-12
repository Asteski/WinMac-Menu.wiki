| Key | Values | Default | Notes / Synonyms / Deprecated |
|-----|--------|---------|--------------------------------|
| Corners | rounded \| square | (n/a) | Modern style only (not written by default) |
| FolderShowOpenEntry | true \| false | true | Adds "Open <folder>" entry at top when single-click open enabled |
| FolderSubmenuDepth | 1..4 | 4 | Max recursive depth for folder submenus |
| FolderSubmenuOpen | single \| double | single | single = activate on first click; double = require second click (omitted from generated INI unless changed) |
| LogConfig | off \| basic \| verbose \| true \| false \| 0/1/2 | off | basic=true=1, verbose=2 |
| LogFolder | path | (exe dir) | Dynamic file naming (see logging) |
| MenuStyle | legacy | legacy | modern hidden unless compiled with ENABLE_MODERN_STYLE |
| MenuWidth | 226..255 | 0 | Modern style only (ignored otherwise) |
| RecentLabel | fullpath\|name | fullpath | name synonyms: filename,file,leaf |
| RecentMax | integer (1..64) | 12 | Caps recent submenu items |
| RecentShowCleanItems | true \| false | true | Adds clear command to recent submenu |
| RecentShowExtensions | true \| false | true | RecentHideExtensions (deprecated inverse) overrides if present |
| RunInBackground | true \| false | true | Stay running in background; false = exit after menu closes |
| ShowDotfiles | false \| true \| filesonly \| foldersonly | false | true=both; synonyms: files-only/folders-only |
| ShowFileExtensions | true \| false | true | Back-compat: ShowExtensions; HideExtensions (deprecated inverse) overrides if present |
| ShowFolderIcons | true \| false | false | Uses system small folder icon (unless per-item icon) |
| ShowHidden | true \| false | false | Hidden attribute files |
| ShowIcons | true \| false | true | Toggle available from tray menu; LegacyIcons (deprecated) still accepted |
| ShowOnLaunch | true \| false | true | When in background mode, show menu on first launch (set false to start silently) |
| ShowTrayIcon | true \| false | true | Show system tray icon when running in background |
| StartOnLogin | true \| false | false | Add to Windows startup (requires elevation to change) |
| TaskKillExcludes | Appliction display name | Nexus,NxDock | Exclude specific applications by name, separated with colon |
| TaskKillIgnoreSystem | true \| false | true | Hide system processes  |
| TaskKillListWindows | true \| false  | false | List every window of all foreground applications |
| TaskKillMax | integer (1..64) | 10 | Limit amount of applications listed |
| TaskKillShowIcons | true \| false  | true | Show application/window icons |