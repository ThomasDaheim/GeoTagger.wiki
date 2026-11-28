# Installation

GeoTagger runs on Windows (Linux and macOS should work, but aren't tested). There is no installer yet - it is built from the sources.

## What you need

* JDK 25 - Gradle comes with the projects (`gradlew`)
* [ExifTool](https://exiftool.org) - the Windows executable, e.g. `exiftool.exe`
* optional, for "Find place": a free [GeoNames](https://www.geonames.org/login) user (enable the free web services in your account) or a [Mapbox](https://www.mapbox.com) access token
* optional, for "Find altitude": a folder for SRTM files, and an [openrouteservice](https://openrouteservice.org) API key for the gaps

## Build

GeoTagger needs three libraries in the local maven repository. Build them first, in this order:

1. [JavaHelper](https://github.com/ThomasDaheim/JavaHelper): `gradlew build`
2. [ExifToolHelper](https://github.com/ThomasDaheim/ExifToolHelper): `gradlew build`
3. [GeoHelper](https://github.com/ThomasDaheim/GeoHelper): `gradlew build`

Then [GeoTagger](https://github.com/ThomasDaheim/GeoTagger): `gradlew build`

## Start

`build\install\GeoTagger\bin\GeoTagger.bat` - or `gradlew run` in the GeoTagger folder.

For the desktop or the start menu: create a shortcut to `GeoTagger.bat`, then shortcut -> Properties -> "Change Icon..." and select `GeoTagger.ico` from the same folder.

At the first start GeoTagger looks for ExifTool on the PATH. If it isn't there, GeoTagger asks for it in the [Preferences](Preferences). The status bar shows the ExifTool in use, e.g. `ExifTool 13.59 - C:\Tools\exiftool.exe`; "Help" -> "About GeoTagger" shows it as well.
