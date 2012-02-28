> _Setting up PostGIS always makes me want to hurt someone._ -- Aaron

[See Aaron's tips here »](https://github.com/straup/postgis-tools)

Schuyler say - Do it once, then:

`createdb -Ttemplate_postgis my_postgis_db`

Tips for [importing Natural Earth](https://github.com/straup/naturalearth-tools) data into PostGIS.

**Get SHPs into PosGIS**

`shp2pgsql -dID -s 900913 countyp020.shp county_geometries | psql -U esquire`

Note: 4326 is geographic. 900913 is web mercator. This the the input (existing) projection of the data.

**Exporting PostGIS geometries out to SHP shapefile format**

`pgsql2shp -u user_name -f path_to_shapefile_to_import.shp db_name destination_table`


**Rename the columns:**

**RegEx for PostSQL quick prep insert**

Find (with GREP turned on in BBEdit):

`^(\d+)\t.+\t.+\t(.+)$`

Replace:

`UPDATE planet_osm_point SET country='\2' WHERE osm_id=\1;`

Then upload that file to Geo

Get into that database

`psql -U user_name`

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

`db_name=> UPDATE planet_osm_point SET country='Elsewhere' WHERE osm_id=1133916606;`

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





# To setup a new PostGIS database:

`sudo -u postgres createuser user_name`

Shall the new role be a superuser? (y/n) n

Shall the new role be allowed to create databases? (y/n) n

Shall the new role be allowed to create more new roles? (y/n) n

`sudo -u postgres createdb -O !$ !$`

`sudo -u postgres createdb -O db_name db_user`

# let’s see if everything worked...

`psql -U friendfinder`

Welcome to psql 8.3.10, the PostgreSQL interactive terminal.

`db_name=> \d`

No relations found.

`db_name=> \q`

`sudo -u postgres createlang plpgsql db_name`

`cd /usr/share/po`

po-debconf/             polkit-1/               popularity-contest/     postgresql/             postgresql-8.3-postgis/ postgresql-common/      

`cd /usr/share/postgresql-8.3-postgis/utils/`

`ls`

create_undef.pl  postgis_proc_upgrade.pl  postgis_restore.pl  profile_intersects.pl  README  test_estimation.pl  test_joinestimation.pl

`cd ../`

`ls -l`

total 2980
-rw-r--r-- 1 root root  216017 2009-12-23 06:14 lwpostgis.sql
-rw-r--r-- 1 root root  159629 2009-12-23 06:14 lwpostgis_upgrade.sql
-rw-r--r-- 1 root root 2656271 2009-12-23 06:14 spatial_ref_sys.sql
drwxr-xr-x 2 root root    4096 2010-04-30 17:17 utils

`psql -U postgres friendfinder`

Welcome to psql 8.3.10, the PostgreSQL interactive terminal.

`db_name=# \q`

`psql -U postgres db_name < lwpostgis.sql`

# Lots of stuff streams by, ending in:

CREATE FUNCTION

COMMIT

# we need to run this as -User postgres so the permissions are right

`nate@geo:/usr/share/postgresql-8.3-postgis$ psql -U postgres db_name < spatial_ref_sys.sql`

# Lots of stuff streams by, ending in:

INSERT 0 1

COMMIT

VACUUM

`psql -U postgres db_name`

Welcome to psql 8.3.10, the PostgreSQL interactive terminal.

`db_name=# \d`

              List of relations
 Schema |       Name       | Type  |  Owner   
--------+------------------+-------+----------
 public | geometry_columns | table | postgres
 public | spatial_ref_sys  | table | postgres
(2 rows)


** we need to set this back to friendfinder from -User postgres so the permissions are right going forward.**

`db_name=# alter table geometry_columns owner to user_name;`

ALTER TABLE

`db_name=# alter table spatial_ref_sys owner to user_name;`

ALTER TABLE

**# did we do it right?**

`db_name=# \d`

                List of relations
 Schema |       Name       | Type  |    Owner     
--------+------------------+-------+--------------
 public | geometry_columns | table | user_name
 public | spatial_ref_sys  | table | user_name
(2 rows)

We're done!

`db_name=# \q`

`cd ../map_data/`

`ls -l`

total 161224
-rw-rw-r-- 1 nate nate 70356630 2011-12-09 16:42 amsterdam.osm.bz2
-rw-rw-r-- 1 nate nate 78284593 2011-12-09 16:57 merged.osm.bz2
-rw-rw-r-- 1 nate nate 16270258 2011-12-09 16:43 san-francisco.osm.bz2

** now import those...**