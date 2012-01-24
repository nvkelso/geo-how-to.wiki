**Install software**

* Python 2.6+ (might need to upgrade the default version that ships with Mac OS X)
* PostGIS (a nasty install process, required to give TileStache a shapefile after “importing” it into PostGIS).
* TileStache (has some dependencies)
* 		sudo easy_install modestmaps
* 		sudo easy_install werkzeug
* Mapnik	 (easy Mac installer)
* TileMill (generate MBTiles, needs TileStream node.js server to serve them to a normal Z/X/Y.ext image end point, works with SHP files as long as they are in a ZIP archive).


* [TileMill](http://mapbox.com/tilemill/) - 2nd generation of open source cartography tools from Development Seed. Uses carto css like language to style maps, can host on MapBox.com.

* [CartoDB](http://cartodb.com/) - 2nd generation of open source cartography tools from Vizzuality. Like Google Fusion Tables.


NOTE: All of the instructions below assume you’ve generalized your map data to work at less detailed zoom levels (the lines aren’t too detailed, your file size goes down > super fast download) like: [MapShaper.org](http://mapshaper.org)

If you don't have PostGIS or the rest of the open gis stack installed, check out [ultimate osx geo install guide](http://kelso.it/x/144) by @tokumine. For the Mac, you'll want to download most packages from [KingChaos](http://www.kyngchaos.com/software:frameworks).

Tutorials:
[http://www.bostongis.com/pgsql2shp_shp2pgsql_quickguide.bqg](http://www.bostongis.com/pgsql2shp_shp2pgsql_quickguide.bqg)