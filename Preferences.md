# Preferences

"Preferences..." in the [Toolbar](Toolbar).

![Preferences](https://raw.githubusercontent.com/wiki/ThomasDaheim/GeoTagger/images/preferences.png)

* **ExifTool**: the executable. "Check" tries it.
* **Place service**: GeoNames or Mapbox, for [Find place](Find-place).
  * **GeoNames user**: your free GeoNames user (with the web services enabled in the account).
  * **Mapbox access token**
  * **Language of places**: e.g. `de`, `en` - empty: the default of the service.
  * **Ask between places within**: km - with several places nearby GeoTagger lets you choose (0: never ask).
  * "Check" tries the service with the values typed in.
* **Altitude source**: SRTM with the gaps from openrouteservice, or only one of the two, for [Find altitude](Find-altitude).
  * **SRTM folder**: where the `.hgt` files are and downloads go.
  * **Download missing tiles as**: SRTM1 (30 m, ESA) or SRTM3 (90 m).
  * **SRTM interpolation**: bilinear or the nearest grid point.
  * **openrouteservice key**; "Check" tries it.

"Save" keeps the settings; a changed ExifTool is used right away.
