The Compare Folders plugin lists the differences between two folder trees and copies chosen items from one side to the other. It never deletes on its own. Switch it on in Settings → Plugins → Compare folders.

## Starting a comparison

| Where | Entry | Compares |
| --- | --- | --- |
| Context menu with exactly two folders selected | Compare | The two folders |
| Context menu of the empty part, when the window has exactly two tabs | Compare with the other tab | The folders of the two tabs |
| Context menu of the empty part | Compare folders… | Two folders typed or picked in the Left folder and Right folder fields |

The comparison runs in the background and the window fills as it goes. Cancelling leaves a list marked "Cancelled, the list is incomplete".

## Classes

Every item is matched by its path below the two folders and put in one class:

| Class | Meaning |
| --- | --- |
| Only on the left | The item exists on the left side only |
| Only on the right | The item exists on the right side only |
| Newer on the left | Both exist; the left one was modified later |
| Newer on the right | Both exist; the right one was modified later |
| Different | Both exist with the same modification time but different size or contents |
| Identical | Both are equal. Hidden until switched on. |

A folder that exists on one side only is one row, not one row per file inside it. Symbolic links are compared by their targets and never followed.

## Equality test

By default two files are equal when their size and modification time match. Times two seconds apart count as equal, because FAT stores times in two-second steps.

Compare contents reads files of equal size and compares their bytes instead of their times.

## Acting on rows

Tick rows, then:

| Action | Effect |
| --- | --- |
| Copy to the right | Copies the left item over to the right side |
| Copy to the left | Copies the right item over to the left side |
| Trash the left copy, Trash the right copy | Moves one side's item to the trash |
| Open | Opens the item |

Pick what goes right ticks the rows that are only on the left or newer on the left; Pick what goes left ticks the reverse. Select none clears the ticks. Copies run as file operations: name clashes ask (see [Conflicts](File-Operations#conflicts)), progress shows in the operations list, and Undo works.
