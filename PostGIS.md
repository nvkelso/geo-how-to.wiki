**Get SHPs into PosGIS**

`shp2pgsql -dID -s 900913 countyp020.shp county_geometries | psql -U esquire`

Note: 4326 instead?