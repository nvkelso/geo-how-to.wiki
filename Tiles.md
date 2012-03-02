Once you're done designing your map, you'll have 10s of thousands of tiny image files, hundreds and thousands of megabytes in size. 

You'll need to post these to a public server or host them with a service.

###Tools

* [Estimate number of tiles in bbox](https://gist.github.com/1953554) - Given a WGS84 bounding box and an OSM tile zoom range calculates a total number of tiles and your estimated Amazon cloud costs [(orig gist)](https://gist.github.com/1675606).

* [Map scales-zooms](https://github.com/nvkelso/geo-how-to/wiki/Map-scales---zooms) - Tools for converting between latitude/longitude and TMS tiles names.

* [MBTiles](http://mapbox.com/mbtiles-spec/) - The MBTiles format makes it easy to manage and share thousands or even millions of map tiles. It stores the images in an single SQLite database file. There's also a server version.

* [TileStache](http://tilestache.org/) - A Python-based server application that can serve up map tiles based on rendered geographic data.  It’s an open source WMS server that is simple and suited to the needs of designers and cartographers.