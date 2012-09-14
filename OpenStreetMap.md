###Importing to PostGIS

See the separate [PostGIS]() page for overview.

Edit PostgreSQL 8.4.x settings:

`shared_buffers = 1024MB`
`maintenance_work_mem = 4096MB`
`checkpoint_segments = 20`
`autovacuum = off`

Import with a command like:

`osm2pgsql --merc --slim -C 26000 -d geo /Volumes/Data/osm/planet-110803.osm`

[osm2pgsql Style files](http://svn.openstreetmap.org/applications/utils/export/osm2pgsql/default.style) - Import population of cities and other special flags.

Also ability to clip (crop, filter) just a tiny bit of OSM by geography or tag:

`/usr/local/osm/osmfilter planet-latest.osm --keep-ways=building= --drop-relations -o=buildings.osm`

Further reading: [OSMfilter](http://wiki.openstreetmap.org/wiki/Osmfilter)

Get planet.osm from (many confusing links):

* [http://wiki.openstreetmap.org/wiki/Planet.osm](http://wiki.openstreetmap.org/wiki/Planet.osm)

**Background reading**

* [osm2pgsql benchmarks](http://wiki.openstreetmap.org/wiki/Osm2pgsql/benchmarks)
* [PostGres optimization](http://www.postgresql.org/docs/8.3/interactive/runtime-config-resource.html)

###Inspecting data attributes (tags) on OSM.org

Use the + on the right side of the OSM.org map viewer. Then check the Data box. Make sure you're zoomed in far enough. The features will highlight in the map and list in the left sidebar. Click on to get a summary. There is also a link to the full details. Note: some features are part of larger "relations", the relation carries the attributes and you'll need to link up to that to read them.

###More about tags:

* [TagInfo for learning all values associated with key](http://taginfo.openstreetmap.org/keys/boundary_type)
* [Boundary example on the OSM wiki](http://wiki.openstreetmap.org/wiki/Boundaries)
* [Tag:boundary_maritime on OSM wiki](http://wiki.openstreetmap.org/wiki/Tag:boundary%3Dmaritime)

###OSM Data Dictionary:

* [Geofabrik OSM - GIS Guide](http://www.geofabrik.de/data/geofabrik-osm-gis-standard-0.6.pdf) (pdf) - What's actual in there?

###Editing OSM:

Is a bitch. Potlatch 1 is more useful for editing roads and such. Hover over the Edit tab until you see that option, click on the appropriate link.

[Guide from MapBox](http://mapbox.com/blog/satellite-tracing-osm/) - Getting started with JOSM editor, tracing from satellite imagery.