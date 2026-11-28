# Find place

Country code, country, state, city and sublocation from the coordinates - like GeoSetter's "Ortsdaten".

* With selected files their place is overwritten; without selection all listed files with coordinates but without place get one.
* Service: [GeoNames](https://www.geonames.org) (free user) or [Mapbox](https://www.mapbox.com) (access token), and the language of the names - see [Preferences](Preferences).
* One request per cell of about 100 m, cached for the session.
* One undo step for the whole run; the status bar sums it up, problems (e.g. quota used up) come as a message.

## Choose place

With GeoNames several places or districts may lie close to a photo. If more than one is within the distance set in the preferences ("Ask between places within", default 1 km, 0 = never ask), GeoTagger asks once per group of files with the same places:

![Choose place](https://raw.githubusercontent.com/wiki/ThomasDaheim/GeoTagger/images/choose-place.png)

* The list shows "state; city; sublocation (distance)", the best answer first. The fields below can be edited.
* "Use" and "Cancel" are always there. The buttons for the rest of the run appear only while it has more files: "Use for all" and "Cancel all" if other files of the run would change, "Nearest for all" if more windows would follow.
* **Use**: these files get the place as shown in the fields.
* **Use for all**: these files and all files of the run not decided in an earlier window get these values - including the files that needed no window. No more windows.
* **Nearest for all**: these files and the rest of the run get the best answer, no more windows.
* **Cancel** (Esc): these files stay as they are.
* **Cancel all**: stops the run - no file changes.
