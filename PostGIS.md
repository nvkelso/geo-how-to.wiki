**Get SHPs into PosGIS**

`shp2pgsql -dID -s 900913 countyp020.shp county_geometries | psql -U esquire`

Note: 4326 instead?


**Rename the columns:**

**RegEx for PostSQL quick prep insert**

Find (with GREP turned on in BBEdit):

`^(\d+)\t.+\t.+\t(.+)$`

Replace:

`UPDATE planet_osm_point SET country='\2' WHERE osm_id=\1;`

Then upload that file to Geo

Get into that database

`psql -U vpro`

_Describe the schema of that DB_

`\d`
                     List of relations
 Schema |             Name              |   Type   | Owner 
--------+-------------------------------+----------+-------
 public | coastline                     | table    | vpro
 public | coastline_gid_seq             | sequence | vpro
 public | geometry_columns              | table    | vpro
 public | planet_osm_line               | table    | vpro
 public | planet_osm_line_z10           | view     | vpro
 public | planet_osm_line_z11           | view     | vpro
 public | planet_osm_line_z12           | view     | vpro
 public | planet_osm_line_z13           | view     | vpro
 public | planet_osm_line_z14           | view     | vpro
 public | planet_osm_line_z15plus       | view     | vpro
 public | planet_osm_line_z15plus_big   | view     | vpro
 public | planet_osm_line_z15plus_small | view     | vpro
 public | planet_osm_nodes              | table    | vpro
 public | planet_osm_point              | table    | vpro
 public | planet_osm_polygon            | table    | vpro
 public | planet_osm_rels               | table    | vpro
 public | planet_osm_roads              | table    | vpro
 public | planet_osm_ways               | table    | vpro
 public | spatial_ref_sys               | table    | vpro
(19 rows)

_Target a table?_

`\d planet_osm_point;`

`alter table planet_osm_point  add column country varchar(16);`

_Test a couple_

`vpro=> UPDATE planet_osm_point SET country='Elsewhere' WHERE osm_id=1133916606;`

UPDATE 1

# Now run the big file:

`\i ~/osm_places_netherlands.pgsql `

A lot of update statements whirl by.

# Test result:

`select country, count(osm_id) from planet_osm_point group by country;`

   country   |  count  
-------------+---------
             | 1110038
 Elsewhere   |   41961
 Netherlands |    6152
(3 rows)