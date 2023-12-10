Info
====

* https://www.rainviewer.com/api/weather-maps-api.html
* http://www.maptiler.org/google-maps-coordinates-tile-bounds-projection/

Getting Maps
============

* Get JSON meta info from: https://api.rainviewer.com/public/weather-maps.json
* `host` contains the base URL to use
* `radar.past.{N}.path` contains `path` to add to `URL` for each `N` images
* Image URLs are then: `host` + `path` + {options} + `.png`
* See [here](https://www.rainviewer.com/api/weather-maps-api.html) for options

ex:
```
https://tilecache.rainviewer.com/v2/radar/1702149600/512/6/47.42/-122.59/4/1_1.png
```
{host}+{path}/{size}/{z}/{lat}/{lon}/{color}/{smooth}_{snow}.png


Weather Map to Google Map
=========================
Basic Google Map URL:
```
https://www.google.com/maps/@{lat},{lon},{z}z
```
ex:
https://www.google.com/maps/@47.42,-122.59,6z

The PNGs generated from the rainviewer API do not match to browser rendered Google map using same lat/lon/z.

