# Reading and writing

All metadata is read and written with [ExifTool](https://exiftool.org).

## What GeoTagger writes

| Value | Tags |
|---|---|
| Latitude, longitude | EXIF GPS; for videos QuickTime `Keys:GPSCoordinates` and `UserData:GPSCoordinates`; XMP |
| Altitude | EXIF `GPSAltitude` / `GPSAltitudeRef`, for videos in the QuickTime coordinates; XMP |
| Country code, country, state, city, sublocation | IPTC and XMP (`photoshop:*`, `Iptc4xmpCore:*`) |
| Time zone | EXIF `OffsetTimeOriginal` (not for videos and sidecars) |

* Nothing else changes - e.g. the capture time and the direction a phone wrote stay as they are.
* JPEG, TIFF, PNG, HEIC, RAW (CR2, CR3, NEF, ARW, DNG, ...) and videos (MOV, MP4, M4V) are written directly. For AVI and MTS GeoTagger writes a sidecar `<name>.xmp`.
* ExifTool keeps the original as `<file>_original`. The saved file keeps the file dates of the original.
* Files changed by another program since loading are skipped and keep their changes.

## What GeoTagger only reads

Make, model, lens, exposure, focal length, image size, file size and rating - for the optional columns of the [File list](File-list) and the image info popup on the [Map](Map). The tab "Image info" shows all tags of the selected file.

## `.xmp` files of other programs

GeoTagger also reads the `.xmp` next to a file - `<name.ext>.xmp` (darktable), else `<name>.xmp` (Lightroom):

* Coordinates, altitude and place the file doesn't have are taken from it - as unsaved changes ("Values from .xmp", one undo step). "Save" writes them into the file.
* Rating and camera data fill gaps.
* A window "Values of .xmp files" lists the files that got values, and the files whose `.xmp` contradicts the file (coordinates more than 50 m apart, altitude more than 1 m, another place). The values of the file stay.
