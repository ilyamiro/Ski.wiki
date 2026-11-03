Ski follows the XDG base directories. The paths below use the defaults: `~/.config` for `XDG_CONFIG_HOME`, `~/.local/share` for `XDG_DATA_HOME`, `~/.local/state` for `XDG_STATE_HOME`, `~/.cache` for `XDG_CACHE_HOME`.

## Settings

| Path | Contents |
| --- | --- |
| `~/.config/ski/settings.json` | Every option of the Settings window, keybindings, plugin switches. See [[Settings]]. |
| `~/.config/ski/managed.json` | Settings fixed from outside, such as by the home-manager module, which win over `settings.json`. Ski only reads it. See [Settings managed by home-manager](Settings#settings-managed-by-home-manager). |
| `~/.config/ski/pins.json` | Pinned folders and files |
| `~/.config/ski/servers.json` | Servers kept in the sidebar, and recent server addresses. No passwords. |
| `~/.config/ski/open_with.json` | "Always for this file" choices: file path → application |
| `~/.config/ski/folder_icons.json` | Picture icons of folders: folder path → picture path |
| `~/.config/ski/folder_glyphs.json` | Glyph icons of folders |
| `~/.config/ski/tags.json` | Tag colors |
| `~/.config/ski/actions/` | [[Custom Actions]] |

## State

| Path | Contents |
| --- | --- |
| `~/.local/state/ski/themes/` | Custom themes, one JSON file each. See [[Themes and Appearance]]. |
| `~/.local/state/ski/bookmarks.json` | Bookmarked files and folders |
| `~/.local/state/ski/chooser-size` | Size of the file dialog when last closed |
| `~/.local/state/ski/chooser-folders` | The folder each program last chose something in |
| `~/.local/state/ski/mounts` | Servers Ski mounted with `sshfs` or `rclone` |
| `~/.local/share/ski/recent.json` | Ski's history for Recent, 200 entries |
| `~/.local/share/ski/tag-paths.json` | Paths Ski has seen tagged, for `tag:` search |

## Cache

| Path | Contents |
| --- | --- |
| `~/.cache/ski/thumbs/` | Thumbnails. Safe to delete; Ski makes them again. |
| `~/.cache/thumbnails/` | Shared freedesktop.org thumbnails, read and written by Ski and other programs |

## Shared with the desktop

| Path | Contents |
| --- | --- |
| `~/.local/share/Trash/` | The trash of the home disk |
| `~/.local/share/recently-used.xbel` | The desktop's recent files, read for Recent |
| `~/.config/mimeapps.list` | Default applications, written by "Always for this file type" and Settings → Applications |
| `~/.config/user-dirs.dirs` | Locations of Desktop, Documents and the other user folders |
| `~/Templates` (the desktop's Templates folder) | Templates for New file |
| Extended attribute `user.xdg.tags` | Tags of a file |
| `$XDG_RUNTIME_DIR` | The socket of the background process, and server mounts |

## Resetting Ski

To return to the defaults, close every Ski window, end the background process (`pkill -x ski`), and delete `~/.config/ski/settings.json`. Delete the whole `~/.config/ski/`, `~/.local/state/ski/` and `~/.local/share/ski/` to remove pins, bookmarks, servers, themes and history as well.

In [[Administrator Mode]] Ski reads these files from the home of the user who started it and writes none of them.
