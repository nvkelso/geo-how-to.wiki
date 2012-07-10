For merging and importing OSM data:

    osmosis --rx berlin.osm.bz2 --rx new-york.osm.bz2 --rx paris.osm.bz2 --rx london.osm.bz2 --merge --merge --merge --log-progress --wx merged.osm.bz2

Use the result in osm2pgsql »