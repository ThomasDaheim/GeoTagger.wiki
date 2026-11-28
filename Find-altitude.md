# Find altitude

The altitude from the coordinates.

* With selected files their altitude is overwritten; without selection all listed files with coordinates but without altitude get one.
* Sources (see [Preferences](Preferences)):
  * local SRTM files (`.hgt`) in a folder of your choice
  * [openrouteservice](https://openrouteservice.org) (API key) - for the gaps of SRTM, or alone
* Missing SRTM tiles are downloaded after a question ("up to x MB"):
  * SRTM1 from ESA - 30 m, the default; outside 60° N - 56° S, where ESA has none, SRTM3
  * SRTM3 from viewfinderpanoramas.org - 90 m
* With SRTM1 set, SRTM3 tiles already in the folder are offered for an upgrade: SRTM3 is too coarse on steep slopes. A tile is never replaced by a coarser one.
* Tiles ESA doesn't have (e.g. on the coast) are remembered for 30 days.
* Interpolation: bilinear (default) or the nearest grid point.
* One undo step for the whole run.

Phone photos often differ from SRTM by some metres - phones and GPX tracks may measure the height above the ellipsoid instead of above sea level.
