Between Mapnik, Cascadenik, and Carto, you have a few options for rendering OSM data to tiles. Here are several open source stylesheets to get you started.

##Stylesheets (world wide, zoom 0 to 19+)

* [Toner](https://github.com/migurski/HighRoad) - Transitions between Natural Earth and OSM data in a high-contrast B+W (black and white) map tiles. They are perfect for data mashups and exploring river meanders and coastal zones. Available in three flavors: normal, no labels, only labels.

* [OSM Solar](https://github.com/migurski/OSM-Solar) - Designed for limited storage applications that require extensive areas of pre-rendered maps.

* [Terrain](https://github.com/citytracking/terrain/) - Orient yourself with our terrain tiles featuring hill shading and natural vegetation colors. These tiles showcase advanced labeling and linework generalization of dual-carriageway roads. [Background reading](http://mike.teczno.com/notes/osm-us-terrain-layer.html)

* [MapBox Streets]() - tk tk tk

* [MapBox Light]() - tk tk tk

* [Default OSM.org style](http://wiki.openstreetmap.org/wiki/Mapnik) - Matches OSM.org but best for technical OSM data exploration, not map display/browsing. Scroll down to: **Rendering with Mapnik** to get the XML checkout out of SVN.

* [Acetate](https://github.com/fortiusone/acetate) - simple basemap designed for quantitative thematic visualizations.

##Stylesheet prototypes (for a specific problem)

* [High Road](https://github.com/migurski/HighRoad) - Makes it easier to draw the road bits by hiding complicated PostGIS queries behind views, so that you can declutter your layer names while ensuring that you’re using the right selection of roads for each zoom level.

* [Transit Map in Tilemill (Carto)](https://github.com/codeforamerica/Transit-Map-in-TileMill) - A nice carto stylesheet for rendering transit maps using the MapBox stack. Includes a nice map legend!

##Icons (public domain)

* [Maki](http://mapbox.com/maki/) - From MapBox, includes 64 different symbols at 3 sizes each. 192 total icons and growing.

* [Airport icons via Mile High Club](https://github.com/nvkelso/mile-high-club) - From @nvkelso, includes ~14 icons with 60 flavors.

* [Ships icons via High Seas](https://github.com/nvkelso/high-seas) - From @nvkelso, about 25 icons.

* [Matt Amos's Map Icons](http://www.asklater.com/matt/wordpress/2008/11/27/icons-04/index.html) - 35 map icons. Transport, emergency, services, entertainment, and landmark.

##Icons (must credit)

* [Map Icon Collection](http://mapicons.nicolasmollet.com/about/about-project/) - a set of more than 700 free icons to use as placemarks for your POI (Point of Interests) locations on your maps.