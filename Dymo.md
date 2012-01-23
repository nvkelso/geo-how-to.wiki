Dymo resolves positions for densely-packed point labels, and results in layouts make your maps look like they’ve been touched by a cartographer. “Maplex quality labeling for point features” via simulated annealing.

* Label placements can be used in Mapnik or ArcMap or MaPublisher or...
* Order your SHP by population descending for cities! (--font-ﬁeld ﬂag)
* Outputs SHP for the label placement by the 20 web map zoom levels
* Can burn the labels into your raster tiles or push to browser to render client side via GeoJSON and other formats

**Download:**

`https://github.com/migurski/Dymo/`

**convert the resulting GeoJSON to SHP:**

(once for labels footprint bbox, then once for townspot point location)

`ogr2ogr -f "ESRI Shapefile" labels/z9-labels.shp labels/z9-labels.json`
`ogr2ogr -f "ESRI Shapefile" labels/z9-points.shp labels/z9-points.json`