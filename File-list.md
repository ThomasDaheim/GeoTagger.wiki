# File list

One row per photo or video of the folder. The list isn't editable - use the [Edit dialog](Edit-dialog), the [Map](Map) or the context menu. Changed, unsaved values are orange.

## Columns

Name, Capture time, Coordinates (like GeoSetter: `N41°24'13.07"; E2°10'27.70"`), Altitude, Code (country code), Country, State, City, Sublocation, Time zone.

The button at the right of the header shows and hides columns. Hidden at first, to be shown there:

* Make, Model, Lens
* Aperture (`f/7.1`), Exposure time (`1/3200 s`), ISO, Focal length (`400 mm`), Focal length (35 mm)
* File size, File date, Image size (`5472 × 3648`), Rating

Lens names that only the maker notes know are read in the background after loading ("Reading lens names: 50 / 120" in the status bar).

Click a header to sort, drag it to move the column. Widths, order and visibility are kept.

## Filters

![Filters](https://raw.githubusercontent.com/wiki/ThomasDaheim/GeoTagger/images/filters.png)

One button per group - each click switches to the next value, after the last one the group shows all files again:

| Button | Values, in the order of the clicks |
|---|---|
| Coordinates | Without coordinates, With coordinates |
| Place | Without place, With place |
| Altitude | Without altitude, With altitude |
| Status | Changed, Unchanged |
| File type | Images, RAW, Videos |

The groups combine; the number next to them counts the result, e.g. "4 of 12 files". "Reset" shows all files again. The filter is restored at the next start, except "Status". An edited file that doesn't match the filter anymore leaves the list at once.

## Context menu

Right click on a file, or Shift+F10 / the menu key for the focused file:

![Context menu of the file list](https://raw.githubusercontent.com/wiki/ThomasDaheim/GeoTagger/images/file-menu.png)

* **Copy coordinates**: e.g. `41.403630, 2.174360` - Google Maps understands it.
* **Copy image data**: a block "GeoTagger" with the current values (also unsaved ones) and below all tags ExifTool reports for the file.
* **Paste data to n files**: for the selected files - coordinates, altitude and place from a copied block, or just coordinates copied anywhere (`45.535, 9.233`, `45,535 9,233`, degrees like in the list, also from web pages). The time zone isn't pasted - it belongs to the camera. One undo step; the map moves to the pasted position.
* **Invert selection**
* **Select nearby**: the listed files at the same position, or within ≤ 10 m ... ≤ 1000 m of this file.
* **Show in Explorer**, **Open with default application**
