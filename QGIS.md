The open source alternative to ArcMap, but not as industrial strength. It's a GUI for composing maps and doing simple analysis.

[General tutorials »](http://qgis.spatialthoughts.com/)

**How to:**

* **Relative paths to layers:** QGIS: File > Project Properties > General > Save Paths > Relative. Check.
* [Create conditional labels in QGIS](http://wp.me/p3vr7-ot)
* [How to set custom projections](kelso.it/x/1du) (CRS) in QGIS (YouTube)
* [Table Joins – A New Feature in QGIS 1.7:](http://kelso.it/x/1ds)
* [Spatial joins](http://maps.cga.harvard.edu/qgis/wkshop/join_spatial.php)
* Delete columns in shape files with the essential ["Table Manager"](http://kelso.it/x/1fh) QGIS plugin
* [View Web Mercator map tiles in QGIS](http://help.openstreetmap.org/questions/400/how-to-get-openstreetmap-as-a-raster-layer-in-qgis) - [alternative post] (https://getsatisfaction.com/opengeo/topics/view_gwc_tiles_in_qgis) [nvkelso's github repo](https://github.com/nvkelso/qgis-openlayers-plugin)
* [Running Scripts in the QGIS Python Console](http://spatialgalaxy.net/2012/01/27/qgis-running-scripts-in-the-python-console/comment-page-1/)
* **Adding latitude and longitude columns** to point geometry files: Vector menu > Geometry tools > Export/add geometry columns. Choose the layer to process. Set the export path/filename. Press go.

**Be aware:**
_These are for version 1.7ish. Might be fixed in newer versions._

* No warning column can't support value in editing session. Displaying desired out-of-rage value, then on save trashing it.
* "Original CRS" really means "Project's Active CRS (data frame)", not the theme's original CRS in #QGIS.
* QGIS project-on-the-fly breaks geo-processing (though it draws pretty)
* Merging SHPs in #QGIS doesn't match column names but rather column order.
* Seemingly no way to import PRJ file to set new CRS and no easy way to duplicate and modify existing CRS in the list.