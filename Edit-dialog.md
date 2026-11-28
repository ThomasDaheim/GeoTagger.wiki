# Edit dialog

Ctrl+E, a double click on a file or "Edit..." opens it for the selected files.

![Edit dialog](https://raw.githubusercontent.com/wiki/ThomasDaheim/GeoTagger/images/edit-dialog.png)

* Fields: Latitude, Longitude, Altitude (m), Country code, Country, State / province, City, Sublocation, Time zone (UTC offset).
* With several files, fields with different values show "(different)" - leave them and each file keeps its value.
* Coordinates as decimal degrees (`46.5`, `46,5`) or degrees with hemisphere (`48° 08′ 14″ N`, `11° 34′ 32″ O`).
* The time zone as UTC offset, e.g. `+02:00`.
* An empty field deletes the value.
* Invalid input is red and blocks "OK". Ctrl+Z inside the dialog undoes the last change of a field.
* "OK" is one undo step in the main window; "Cancel" or Esc changes nothing.
