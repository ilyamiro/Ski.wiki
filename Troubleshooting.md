## Ski does not start

| Symptom | Cause | Fix |
| --- | --- | --- |
| No window; an error mentions Wayland, `libxkbcommon` or `libEGL` | Graphics libraries missing | Install them as shown in [Installation → Cargo](Installation#cargo). On Nix, start Ski from `nix-shell` or use the Nix package. |
| Blank window, often in a virtual machine | No working OpenGL driver | `LIBGL_ALWAYS_SOFTWARE=1 ski` |
| Ski should use X11 on a Wayland session | Wayland is chosen when `WAYLAND_DISPLAY` is set | `env -u WAYLAND_DISPLAY ski` |
| A new `ski` command shows an old version after an update | The background process of the old version answered | It exits by itself when it notices; or run `pkill -x ski` once |

## Display

| Symptom | Fix |
| --- | --- |
| Interface too small or too large | Settings → Appearance → Size |
| Window not transparent though Opacity is below 100 | The compositor does not support transparent windows, or has it switched off |
| No thumbnails for videos, music, HEIC or AVIF | Install `ffmpeg` |
| No thumbnails on a server | Settings → Files & View → Previews on servers |

## Files

| Symptom | Fix |
| --- | --- |
| `.7z` or `.tar.xz` missing in Compress, or "No tool installed to unpack this kind of archive" | Install the tools listed in [[Archives]] |
| "Could not move to trash" on a drive | The drive's file system has no room for a trash folder or is read-only. Use Delete permanently. |
| Changes made by another program do not show in a folder size | Press `F5` |
| "This disk can't store tags" | The file system (FAT, exFAT, some network shares) has no extended attributes |
| "No terminal found" | Install a terminal, or set the command in Settings → Behavior → Terminal |
| Files copied in Ski paste as text in another program | The compositor lacks the data-control protocol; Ski then offers the paths as text |

## Servers

| Symptom | Fix |
| --- | --- |
| "Install GVfs…" when connecting | Install GVfs with its FUSE part and backends: `gvfs-backends` and `gvfs-fuse` on Debian or Ubuntu; `gvfs-fuse` and `gvfs-smb` on Fedora; `services.gvfs.enable = true` on NixOS. Or install `sshfs` or `rclone`. Log out and in afterwards. |
| "GVfs runs without its FUSE part" | Install `gvfs-fuse` and log out and in |
| Password not remembered | No Secret Service keyring is running. Start GNOME Keyring, KWallet or KeePassXC with its Secret Service integration. |

## Desktop integration

| Symptom | Fix |
| --- | --- |
| Programs still show the GTK file dialog | Check `portals.conf` (see [[Desktop Integration]]), log out and in, and check the program's own setting (Firefox, Chromium) |
| The file dialog is tiled | Add a floating rule for the app id `ski-chooser` |
| "Could not get administrator rights. Is a polkit agent running?" | Start a polkit agent. See [[Administrator Mode]]. |

## Settings

| Symptom | Fix |
| --- | --- |
| "Settings file has an error" | `~/.config/ski/settings.json` is not valid JSON. Fix the line the message names, or delete the file to start from the defaults. |

## Reporting a bug

Open an [issue](https://github.com/ilyamiro/Ski/issues) with:

- the Ski version (the release, or `git rev-parse --short HEAD` for a checkout);
- the distribution;
- Wayland or X11, and the desktop or compositor;
- the steps that lead to the problem;
- the output of `ski` started from a terminal, if it printed errors.
