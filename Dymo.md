**Download:**

`https://github.com/migurski/Dymo/`

**convert the resulting GeoJSON to SHP:**

(once for labels footprint bbox, then once for townspot point location)

`ogr2ogr -f "ESRI Shapefile" labels/z9-labels.shp labels/z9-labels.json`
`ogr2ogr -f "ESRI Shapefile" labels/z9-points.shp labels/z9-points.json`