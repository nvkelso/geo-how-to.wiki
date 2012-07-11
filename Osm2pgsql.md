#Usage:

This will create a series of tables in your PostGIS database that you can then access from Mapnik.

    osm2pgsql -smucK new-york.osm.bz2  -S default.style -U osm -d planet_osm

Where:

`osm2pgsql` - the command

`-smucK` - the options: `s`lim, `m`ercator projection, `u`ft-8 text encoding, `c`reate a new table (remove old if present; use `a` to append instead), and `K`eep coastlines

`new-york.osm.bz2` - the data file

`-S default.style` - the style file with flag

`-U osm` - which user to access PostGIS

`-d planet_osm` - which datatable space to store in PostGIS

Read more at the [manual page »](http://wiki.openstreetmap.org/wiki/Osm2pgsql)

#Gotcha's

* You'll need a -S `style file`, available from OSM's Trac as [default.style](https://trac.openstreetmap.org/browser/applications/utils/export/osm2pgsql/default.style).

* If you're using **High Road** for grouping OpenStreetMap streets by zoom using views, you'll need to drop the views before the osm2pgsql import and rebuild them after. [Read more »](https://github.com/nvkelso/HighRoad)

