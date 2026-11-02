## Copy, cut and paste

| Keys | Menu entry | Action |
| --- | --- | --- |
| `Ctrl+C` | Copy | Puts the selected items on the clipboard to be copied. |
| `Ctrl+X` | Cut | Puts the selected items on the clipboard to be moved. Cut items are drawn faded until they are pasted. |
| `Ctrl+V` | Paste | Copies or moves the clipboard items into the open folder. |

Ski uses the system clipboard. It offers the files as `text/uri-list`, as `x-special/gnome-copied-files` (which tells copy from cut), and as plain text. Files copied in Ski paste into GNOME Files, Dolphin, Thunar and other programs that read these formats, and files copied there paste into Ski. A text editor receives the paths.

Pasting an item into the folder it came from makes a copy beside it named `name (copy).ext`, then `name (copy 2).ext`, and so on.

## Copy to and Move to

Context menu → Copy to… or Move to… opens a folder picker. The selected items are copied or moved into the chosen folder.

## Drag and drop

Press on an item's icon or name and drag. Drop targets:

- a folder in the listing;
- a sidebar place, pin or drive;
- a button of the path bar;
- a tab;
- another Ski window, or another program that accepts files.

| Drop | Result |
| --- | --- |
| On a folder on the same drive | Move |
| On a folder on another drive | Copy |
| With `Ctrl` held | Copy |
| With `Shift` held | Move |

On Wayland the compositor carries the drag from the start, so items can be dropped on any window. Files dropped from other programs into Ski are copied or moved by the same rules. Items that arrive in the open folder are selected.

## Conflicts

When an item with the same name exists in the destination, Ski asks what to do. The dialog shows both items with size and modification time, and marks which one is newer and which is larger.

| Choice | Result |
| --- | --- |
| Replace | The existing item is replaced. |
| Merge | Folders only: the contents of both folders are combined. Conflicts inside are asked about one by one. |
| Keep both | The new item gets the name `name (copy).ext`. |
| Skip | The item is not copied or moved. |
| Cancel | The operation stops. Items already done stay done. |

Apply to all conflicts uses the same choice for every following conflict of this operation.

Ski refuses to put a folder inside itself, and to move an item onto itself.

## The operations list

Copying, moving, deleting, extracting, compressing, and plugin work such as checksum checks run in the background. `Ctrl+J`, or the progress indicator in the header, opens the list of running operations.

Each operation shows its progress, speed and the time left, with these controls:

| Control | Action |
| --- | --- |
| Pause, Resume | Stops and continues the operation. A paused operation keeps its place in the queue. |
| Cancel | Stops the operation. Items already done stay done. |
| Start now | Runs a queued operation at once, beside the running one. |
| Move up, Move down | Changes the order of queued operations. |

### Queue

With Settings → General → Run copies to the same disk one at a time on (default), copies and moves to another disk that write to the same disk run one after the other. Several writes at once slow each other down on a spinning disk. A queued operation shows "Waiting for the disk".

Moves within one file system and deletions are never queued; they take no time.

## Undo and redo

`Ctrl+Z` undoes the last file operation. `Ctrl+Shift+Z` or `Ctrl+Y` redoes it. The toast of an operation also has an Undo button, and the main menu and the folder menu list Undo and Redo.

| Operation | Undo does |
| --- | --- |
| Move, rename, batch rename | Moves or renames the items back |
| Copy, duplicate, create link, new file, new folder, extract, compress | Moves the new items to the trash |
| Move to trash | Restores the items from the trash |
| Change of permissions | Sets the previous permissions |

Permanent deletion cannot be undone. Changes made by plugins that say so (for example Git → Discard changes) are not part of Undo.

## Duplicate

`Ctrl+Shift+D` or context menu → More actions → Duplicate copies the selected items into the same folder as `name (copy).ext`.

## Links

`Ctrl+Shift+M` or context menu → More actions → Create link creates a symbolic link to each selected item, in the same folder, named `Link to name`. Links show an arrow on their icon. Properties of a link shows its target.

## Opening a terminal

`F4`, or context menu → Open in terminal, opens a terminal in the open folder. On a folder in the listing, context menu → Open in → Terminal opens it there. See [Terminal](Opening-Files#terminal).

## Errors

An operation that fails for some items continues with the others and reports the failures at the end, with the reason for each.
