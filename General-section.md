| Section | Key | Values | Default | Notes / Synonyms / Deprecated |
|---------|-----|--------|---------|--------------------------------|
| General | Corners | rounded \| square | (n/a) | Modern style only (not written by default) |
| General | FolderShowOpenEntry | true \| false | true | Adds "Open <folder>" entry at top when single-click open enabled |
| General | FolderSubmenuDepth | 1..4 | 4 | Max recursive depth for folder submenus |
| General | FolderSubmenuOpen | single \| double | single | single = activate on first click; double = require second click (omitted from generated INI unless changed) |
| General | LogConfig | off \| basic \| verbose \| true \| false \| 0/1/2 | off | basic=true=1, verbose=2 |
| General | LogFolder | path | (exe dir) | Dynamic file naming (see logging) |
| General | MenuStyle | legacy | legacy | modern hidden unless compiled with ENABLE_MODERN_STYLE |
| General | MenuWidth | 226..255 | 0 | Modern style only (ignored otherwise) |
| General | RecentLabel | fullpath\|name | fullpath | name synonyms: filename,file,leaf |
| General | RecentMax | integer (1..64) | 12 | Caps recent submenu items |
| General | RecentShowCleanItems | true \| false | true | Adds clear command to recent submenu |
| General | RecentShowExtensions | true \| false | true | RecentHideExtensions (deprecated inverse) overrides if present |
| General | RunInBackground | true \| false | true | Stay running in background; false = exit after menu closes |
| General | ShowDotfiles | false \| true \| filesonly \| foldersonly | false | true=both; synonyms: files-only/folders-only |
| General | ShowFileExtensions | true \| false | true | Back-compat: ShowExtensions; HideExtensions (deprecated inverse) overrides if present |
| General | ShowFolderIcons | true \| false | false | Uses system small folder icon (unless per-item icon) |
| General | ShowHidden | true \| false | false | Hidden attribute files |
| General | ShowIcons | true \| false | true | Toggle available from tray menu; LegacyIcons (deprecated) still accepted |
| General | ShowOnLaunch | true \| false | true | When in background mode, show menu on first launch (set false to start silently) |
| General | ShowTrayIcon | true \| false | true | Show system tray icon when running in background |
| General | StartOnLogin | true \| false | false | Add to Windows startup (requires elevation to change) |
| General | TaskKillExcludes | Appliction display name | Nexus,NxDock | Exclude specific applications by name, separated with colon |
| General | TaskKillIgnoreSystem | true \| false | true | Hide system processes  |
| General | TaskKillListWindows | true \| false  | false | List every window of all foreground applications |
| General | TaskKillMax | integer (1..64) | 10 | Limit amount of applications listed |
| General | TaskKillShowIcons | true \| false  | true | Show application/window icons |