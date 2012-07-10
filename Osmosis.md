For merging and importing OSM data:

    osmosis --rx berlin.osm.bz2 --rx new-york.osm.bz2 --rx paris.osm.bz2 --rx london.osm.bz2 --merge --merge --merge --log-progress --wx merged.osm.bz2

NEXT: Import the result via [osm2pgsql](https://github.com/nvkelso/geo-how-to/wiki/osm2pgsql) to load into PostGIS.

Read more at the [manual page »](http://wiki.openstreetmap.org/wiki/Osmosis)