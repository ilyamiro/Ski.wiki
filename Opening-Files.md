## Default application

Double-click, `Enter`, or context menu → Open with *application* opens a file with the default application for its type. Ski reads the defaults the desktop uses: the `mimeapps.list` files and the `.desktop` entries of installed applications, as `xdg-open` does.

## Open with

Context menu → Open with… opens a dialog that lists applications for the file: Recommended (those that declare the file's type) and Other applications. A search field filters the list.

| Switch | Effect |
| --- | --- |
| Always for this file | Ski opens this one file with the chosen application from now on. Stored in `~/.config/ski/open_with.json`. |
| Always for this file type | The chosen application becomes the default for the file's MIME type, for every program on the desktop. |

When a file has a choice of its own, the dialog shows Forget file choice, which removes it.

## Default applications by category

Settings → Applications sets the default application for whole categories at once:

| Category | MIME types set |
| --- | --- |
| Images | `image/png`, `image/jpeg`, `image/gif`, `image/webp`, `image/bmp`, `image/svg+xml`, `image/tiff` |
| Video | `video/mp4`, `video/x-matroska`, `video/webm`, `video/quicktime`, `video/x-msvideo`, `video/mpeg` |
| Music | `audio/mpeg`, `audio/flac`, `audio/ogg`, `audio/x-wav`, `audio/mp4`, `audio/x-opus+ogg` |
| Documents | `application/pdf`, `application/epub+zip` |
| Text | `text/plain`, `text/markdown`, `text/x-python`, `text/x-csrc`, `application/json`, `application/x-shellscript` |
| Archives | `application/zip`, `application/x-tar`, `application/gzip`, `application/x-7z-compressed`, `application/vnd.rar`, `application/x-xz-compressed-tar` |

Each row shows the current default. Clicking it lists the installed applications that handle the category. The change applies to the whole desktop, not only to Ski.

## Terminal

`F4` or context menu → Open in terminal opens a terminal in the folder. Ski uses the program named in the `TERMINAL` environment variable when it is set and installed. Otherwise it looks for these terminals, in this order: ptyxis, kgx (GNOME Console), gnome-terminal, konsole, xfce4-terminal, kitty, alacritty, foot, wezterm, tilix, terminator, lxterminal, mate-terminal, urxvt, xterm, st, x-terminal-emulator.

Settings → Behavior → Terminal takes a command instead. `{}` in the command stands for the folder:

```
kitty --directory {}
footclient --working-directory={}
```

Without `{}`, the terminal starts in the folder as its working directory. The field shows the terminal Ski found when it is empty.

On a folder of an SSH server, Open in terminal runs `ssh` to the server and opens a shell in the same folder there. See [[Servers]].

## Executable files

Properties → Permissions → Allow running as a program sets or clears the permission. See [[Properties and Permissions]].
