## Drives

Ski lists drives with `lsblk` and mounts them with `udisksctl` (udisks2). The Devices section of the sidebar shows them below Computer, each with a bar for its used space and a tooltip with "*free* free of *total*".

| Setting | Listed |
| --- | --- |
| Settings → Sidebar → Show all disks and partitions on (default) | Every disk and partition, internal ones included |
| Off | Only drives that are plugged in, or mounted under `/run/media`, `/media` or `/mnt` |

## Mount, unmount, eject

| Action | How | What happens |
| --- | --- | --- |
| Mount | Click a drive that is not mounted, or context menu → Mount | `udisksctl mount`. The drive opens once it is mounted. |
| Unmount | Context menu → Unmount | `udisksctl unmount`, with `umount` as a fallback. |
| Eject | The eject button on hover, or context menu → Eject | Unmounts the drive, then powers it off with `udisksctl power-off` where the device allows it. A toast says when the drive can be removed. |

Drives the system mounted itself (`/`, `/boot`, `/home` and others from `/etc/fstab`) have no Unmount or Eject entry.

Unmounting fails while a program uses a file on the drive. Close the program, or leave the drive's folders in every Ski tab, and try again.

## Phones and cameras

Phones (MTP), cameras (PTP) and iOS devices that GVfs mounts appear in the Devices section with a phone icon, named after the device: `mtp:host=Google_Pixel_7_…` shows as "Google Pixel 7". Unlock the phone and choose File transfer on it before it appears. Copying to and from it works as with any folder.

These need GVfs with its MTP, gPhoto2 and AFC backends (`gvfs-backends` on Debian or Ubuntu).
