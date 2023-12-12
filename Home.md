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

* [Google Maps URLs](https://developers.google.com/maps/documentation/urls/get-started)
* [Displaying a Map]( https://www.google.com/maps/@?api=1&map_action=map&parameters) 

Base URL:
```
https://www.google.com/maps/@?api=1&map_action=map&parameters
```
where `parameters` are from:
* `center` - lat/lon
* `zoom` - 0 to 21
* `basemap` - roadmap (default), satellite, or terrain
* `layer` - none (default), transit, traffic, or bicycling

ex:
```
https://www.google.com/maps/@?api=1&map_action=map&basemap=terrain&zoom=8&center=47.42%2C-122.59
```

Weather Map to Google Map (OLD)
===============================
Basic Google Map URL:
```
https://www.google.com/maps/@{lat},{lon},{z}z
```
ex:
https://www.google.com/maps/@47.42,-122.59,6z

Use the 256 option for `size` when fetching tiles from rainviewer. Those appear
to be rendered 1:1. Then, crude simple hack - create equivalent Google Map URL
(see above) and open in a browser. Screen capture that. Then somehow (gimp, etc.)
crop out 256x256 square in the center.

Firefox CLI Screenshot
======================
Ex:
```
firefox --screenshot ~/page.png --window-size 800,600 https://www.google.com/maps/@47.42,-122.59,6z
```
If firefox complains about already running, can use a dummy profile. Use `about:profiles` to create
and then `-P` to specify:
```
firefox -P "CLI" --screenshot ~/page.png --window-size 800,600 https://www.google.com/maps/@47.42,-122.59,8z
```

Use the above to render an image larger than final and then crop out final.
```
firefox --screenshot ~/page.png --window-size 512,512 https://www.google.com/maps/@47.42,-122.59,8z
mogrify -crop '256x256+128+128' page.png
```
**Note** 
  * `mogrify` overwrites the original image
  * `mogrify` seems to strip the alpha channel?
