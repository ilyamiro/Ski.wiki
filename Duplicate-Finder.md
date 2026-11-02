The Duplicate Finder plugin finds files with identical contents and moves extra copies to the trash. Switch it on in Settings → Plugins → Duplicate finder.

## Starting a search

| Where | Entry |
| --- | --- |
| Context menu of a folder | Find duplicate files… (searches that folder) |
| Context menu of the empty part of the listing, or the main menu | Find duplicate files… (searches the open folder) |

The search runs as a file operation in the operations list (`Ctrl+J`), with progress, pause and cancel. A window shows the groups as they are found. Closing the window stops the search.

## How files are compared

1. Files are grouped by size. A size that occurs once has no duplicate.
2. Within a size, the first and last 4 KiB of each file are compared.
3. Files that still match are read in full and compared by SHA-256.

Skipped: empty files, symbolic links, and extra hard links of a file already counted (same inode).

## Choosing copies to remove

Each group lists its files with path and modification time, and the summary shows how much space could be freed. Nothing is selected at first. Tick files by hand, or let a rule tick them in every group:

| Rule | Keeps |
| --- | --- |
| Newest | The copy modified last |
| Oldest | The copy modified first |
| Shortest path | The copy with the shortest path |
| In a folder | The copy inside a chosen folder |

Then Move to trash.

## Safety rules

- One copy of every group always stays. Ticking every copy of a group is not possible.
- A file whose size or modification time changed since the search is left alone.
- Removal goes to the trash, as one step of Undo.
