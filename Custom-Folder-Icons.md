A folder can show a picture or a glyph instead of the folder icon. The custom icon appears in the listing, in the sidebar when the folder is pinned, and in Properties.

## Picture

| To | Action |
| --- | --- |
| Use a picture file of the listing | Context menu of the picture → Use as folder icon. It becomes the icon of the folder that holds it. |
| Choose any picture | Context menu of a folder → Custom icon → Image…, then pick a picture in the dialog |
| Remove it | Properties of the folder (`Alt+Enter`) → Reset icon, under the icon |

The picture is not copied; Ski stores its path. Picture icons are stored in `~/.config/ski/folder_icons.json` as folder path → picture path.

## Glyph

Context menu of a folder → Custom icon → Glyph… opens a grid of the glyphs of the bundled icon font (Symbols Nerd Font). The chosen glyph replaces the folder icon. Glyphs are stored in `~/.config/ski/folder_glyphs.json`.

A folder has either a picture or a glyph. Setting one removes the other.

## From Properties

The Properties dialog of a folder has buttons under the icon to choose a picture or a glyph, and Reset icon when the folder has one.

## The open folder

The context menu of the empty part of the listing has the same Custom icon submenu for the open folder.
