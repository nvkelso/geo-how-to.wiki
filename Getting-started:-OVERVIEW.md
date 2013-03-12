Slippy maps on the web have two parts:

![Tile Previews](https://github.com/nvkelso/geo-how-to/raw/master/images/map_tiles_apart_plus_api.png)

* One or more collections of **image tiles** that form the map. The bulk of this wiki is devoted to making your own tiles.
* An **API framework** that stitches tiles together and handles interactive panning and zooming.

You can use your own tiles even if you use the Google Maps API. Mixing and matching image tiles and API frameworks is a-okay.

**Further reading:** Tom MacWright has a [good writeup »](http://macwright.org/2012/05/15/how-web-maps-work.html)

***

Here are some good **JavaScript API libraries** for developing interactive web maps:

* [Leaflet](http://leafletjs.com/) does most of what [OpenLayers](http://openlayers.org/) does, but with a drastically simpler API. Also checkout [Leaflet Vector Layers](http://geojason.info/leaflet-vector-layers/) for multi-provider support, easy popup window templating, dynamic data support, scale dependent rendering and simple, powerful symbology. Also see: [Rrose](erictheise.github.com/rrose/), @LeafletJS plugin by @erictheise. Useful when you want tooltip popups on mouseover & autoPan flummoxes.
* [Wax](http://mapbox.com/wax/) provides a suite of useful tools for working with Modest Maps, Google Maps, OpenLayers, Leaflet, and Polymaps.
* [Modest Maps](http://github.com/stamen/modestmaps-js) is a no-frills mapping and interaction library built and maintained by [Michal Migurski](http://github.com/migurski), [Tom Carden](http://github.com/RandomEtc), [Tom MacWright](http://github.com/tmcw), and [Shawn Allen](http://github.com/shawnbot).
* [HTMAPL](https://htmapl.com) magically transforms HTML into interactive maps with [jQuery](http://jquery.com) and Modest Maps.
* [Polymaps](http://polymaps.org) is an SVG-powered library by [Mike Bostock](http://github.com/mbostock) and [Stamen](http://stamen.com) with lots of tricks up its sleeves. Depreciated.


And some more **random links** which need to be organized:

* [UTFGrid](http://mapbox.com/mbtiles-spec/utfgrid/) is a technique designed and implemented by [Development Seed](http://developmentseed.org/) that provides map interactivity with low-bandwidth text files.
* [Building a Map Microsite](http://mapbox.com/hosting/building-a-microsite/) - Tutorial from Development Seed.
* [MBTiles](http://mapbox.com/mbtiles-spec/) - The MBTiles format makes it easy to manage and share thousands or even millions of map tiles. It stores the images in an single SQLite database file.