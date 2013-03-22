(back to [general Software](https://github.com/nvkelso/geo-how-to/wiki/Getting-started:-SOFTWARE) section)

###General:

* Brew is good. 
* PIP is good.

## OGR via GDAL with latest and FileGDB support:

1. Download and install the [Esri FileGDB API](http://blog.burhum.com/post/34851795066/installing-gdal-ogr-with-filegdb-support-on-osx-with) as described by Ragi. Don't worry about the aliasing (soft links) bits.

2. `brew install gdal --enable-unsupported -complete --with-postgres --HEAD` - HEAD gets you the development version which is pretty stable and has all the latest goodies. Postgres because it's for big geo data, enable unsupported for FileGDB, complete for more file formats.


