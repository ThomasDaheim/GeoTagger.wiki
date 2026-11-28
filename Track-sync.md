# Track sync

Positions from GPX tracks by the capture time - like GeoSetter's synchronisation.

![Track sync](https://raw.githubusercontent.com/wiki/ThomasDaheim/GeoTagger/images/track-sync.png)

## Settings

* **Tracks**: the loaded tracks (see [GPX tracks](GPX-tracks)), a GPX file, or all GPX files in a folder with its subfolders. Files and folders are read in the background and kept for the session.
* **Files**: "Without coordinates" (the listed files) or "Selection" - with "Overwrite existing" also files that have coordinates.
* **Camera time zone**: the zone the camera clock was set to. Suggested from the maker notes of the camera (Canon), else from the files' `OffsetTimeOriginal`, else the system time zone - the text next to it tells which.
* **Additional offset**: if the camera clock was wrong (positive: camera ahead).
* **Camera clock**: shows the current time as the camera would - set zone and offset until it matches the camera display.
* **Max. time difference**: to the next track point, default 30 min.
* **Assignment**: interpolate between track points, or take the nearest track point.
* **Options**: "Ignore track points in the future", "Take altitude from track", "Write time zone to the file".

Zone and offset apply only to files with the local time of the camera. Photos with their own `OffsetTimeOriginal` and videos with a UTC time - typically from the phone that records the track - keep their time ("(own zone)" in the preview).

## Preview

The table updates with every change: camera time, corrected time (UTC), position and the gap to the next real track point. Green: matched, orange: large gap, grey: no match. "Apply" takes the positions as one undo step and shows the files on the map; nothing is written before "Save".

All settings but the time zone are remembered for the next time.
