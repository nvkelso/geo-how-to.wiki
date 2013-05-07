The open source alternative to ArcMap, but not as industrial strength. It's a GUI for composing maps and doing simple analysis.

* [General tutorials »](http://qgis.spatialthoughts.com/)
* [More "How do I do that in QGIS" tutorials »](http://hub.qgis.org/projects/quantum-gis/wiki/How_do_I_do_that_in_QGIS)

**How to:**

* **Relative paths to layers:** QGIS: File > Project Properties > General > Save Paths > Relative. Check.
* [Create conditional labels in QGIS](http://wp.me/p3vr7-ot)
* [How to set custom projections](kelso.it/x/1du) (CRS) in QGIS (YouTube)
* [Table Joins – A New Feature in QGIS 1.7:](http://kelso.it/x/1ds)
* [Spatial joins](http://maps.cga.harvard.edu/qgis/wkshop/join_spatial.php)
* Delete columns in shape files with the essential ["Table Manager"](http://kelso.it/x/1fh) QGIS plugin
* [View Web Mercator map tiles in QGIS](https://github.com/nvkelso/qgis-openlayers-plugin)
* [Running Scripts in the QGIS Python Console](http://spatialgalaxy.net/2012/01/27/qgis-running-scripts-in-the-python-console/comment-page-1/)
* **Adding latitude and longitude columns** to point geometry files: Vector menu > Geometry tools > Export/add geometry columns. Choose the layer to process. Set the export path/filename. Press go.
* [TopoColour plugin](http://www.maths.lancs.ac.uk/~rowlings/Qgis/Plugins/Documentation/topocolour/) - TopoColour uses graph theory to colour polygon layers. Furthermore it can save the adjacency as a DOT format file and create a layer showing the adjacencies.
* [Color Brewer for QGIS](http://anitagraser.com/2012/12/21/new-qgis-symbol-packages/) - Directly color code polygons in GIS application using the Color Brewer colors.

**Be aware:**
_These are for version 1.7ish. Might be fixed in newer versions._

* No warning column can't support value in editing session. Displaying desired out-of-rage value, then on save trashing it.
* "Original CRS" really means "Project's Active CRS (data frame)", not the theme's original CRS in #QGIS.
* QGIS project-on-the-fly breaks geo-processing (though it draws pretty)
* Merging SHPs in #QGIS doesn't match column names but rather column order.
* Seemingly no way to import PRJ file to set new CRS and no easy way to duplicate and modify existing CRS in the list.