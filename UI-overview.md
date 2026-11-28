# UI overview

![Main window](https://raw.githubusercontent.com/wiki/ThomasDaheim/GeoTagger/images/main-window.png)

The layout follows GeoSetter:

1. [Toolbar](Toolbar) at the top: open a folder, edit, find place and altitude, track sync, save, undo / redo, preferences, help
2. [File list](File-list) at the top left, with the filters above it
3. Preview at the bottom left: `|<` `<` `>` `>|` go through the listed files, `100 %` shows the picture in its real size (and fits it again). RAW files and videos show their embedded preview.
4. Two tabs at the top right:
   * [Map](Map) with the files of the folder
   * "Image info": all tags of the selected file, as ExifTool reports them
5. [GPX tracks](GPX-tracks) at the bottom right: the tracks of the folder and the points of the selected tracks
6. Status bar: `12 files (8 with coordinates) - 1 selected`, and what GeoTagger is doing

![Image info](https://raw.githubusercontent.com/wiki/ThomasDaheim/GeoTagger/images/image-info.png)

## How changes work

* Every change - edit dialog, map, paste, Find place, Find altitude, Track sync - is first kept in GeoTagger. Changed values are shown in orange.
* "Save" writes them into the files. Until then Ctrl+Z / Ctrl+Y undo and redo them; Find place, Find altitude and Track sync are one step each.
* Closing GeoTagger or opening another folder with unsaved changes asks first.

## Keyboard

| Key | Action |
|---|---|
| Ctrl+O | Open folder |
| Ctrl+E | Edit the selected files |
| Ctrl+S | Save |
| Ctrl+Z / Ctrl+Y | Undo / Redo |
| Shift+F10, menu key | Context menu of the file list |
| F1 | Online help (this wiki) |
