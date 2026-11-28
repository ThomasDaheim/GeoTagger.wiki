# Map

The map is based on [Leaflet](https://leafletjs.com) with OpenStreetMap and other layers (button at the top right). After loading a folder it shows all files.

* Markers: saved positions blue, changed ones orange, selected files red. Close markers are grouped into clusters with their number - zoom in or click to open them.
* Top left: the coordinates under the mouse and of the map center, e.g. `Center: 41.40591 | 2.17255`.
* A click on a marker selects its file; Ctrl + drag selects all files in the rectangle, with Shift they are added to the selection.
* Set positions:
  * drag files from the list onto the map
  * drag the marker of a selected file
  * right click -> "Set position of n files here"
* The tracks checked in the [GPX tracks](GPX-tracks) list are shown as lines.

## Context menu

![Context menu of the map](https://raw.githubusercontent.com/wiki/ThomasDaheim/GeoTagger/images/map-menu.png)

* **Copy coordinates**, **Copy image data**: only on the marker of a file, for that file (not on a cluster)
* **Set position of n files here**: the selected files get the position of the right click
* **Paste data to n files**: like in the [File list](File-list)
* **Zoom to all files**, **Zoom to selected files**
* **Show image info**: the popup for the selected file (exactly one, with coordinates)
* **Select nearby**: the files within ≤ 10 m ... ≤ 1000 m of the right click

## Image info popup

Like in GeoSetter: name, capture time, coordinates, altitude, place, camera, lens, exposure and focal length, with the links "Copy image data" and "Select nearby". It always shows the current values. An open popup follows the selection: a selected file with coordinates gets it, a file without closes it. A click on the empty map closes it.
