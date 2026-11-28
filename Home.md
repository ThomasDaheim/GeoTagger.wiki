# GeoTagger

Sets coordinates, place, altitude and time zone of photos and videos - on a map, from GPX tracks or from web services.

![GeoTagger](https://raw.githubusercontent.com/wiki/ThomasDaheim/GeoTagger/images/main-window.png)

## Why another geotagger?

For years my working horse for this job was [GeoSetter](https://geosetter.de). Version 4.0.49 isn't maintained anymore, so GeoTagger rebuilds the parts of it I still need, in Java / JavaFX:

* sync photos and videos from smartphone and camera with GPX tracks - including the clock offset and the time zone of the camera
* set positions on a map: drag files onto it, drag markers, paste coordinates
* add the place (country, state, city, sublocation) and the altitude from the coordinates

All metadata is read and written with [ExifTool](https://exiftool.org). Nothing is written before you press "Save", and ExifTool keeps the original file.

## Help on GeoTagger

* [Installation](Installation)
* [UI overview](UI-overview)
* [Toolbar](Toolbar) - incl. Help and About
* [File list](File-list) - columns, filters, context menu
* [Map](Map) - markers, context menu, image info popup
* [Edit dialog](Edit-dialog)
* [Find place](Find-place)
* [Find altitude](Find-altitude)
* [Track sync](Track-sync)
* [GPX tracks](GPX-tracks)
* [Reading and writing](Reading-and-writing) - which tags, `.xmp` files, the original file
* [Preferences](Preferences)

"Help" -> "Online help" (or F1) in GeoTagger opens this wiki.
