(See also: [Import OSM into PostGIS »](https://github.com/nvkelso/geo-how-to/wiki/Import-OSM-into-PostGIS))

> _Setting up PostGIS always makes me want to hurt someone._ -- Aaron

To initially set up PostGIS we need to create a database called: `template_postgis`. After creating this template, all new databases that need spatial support can be cloned from this one. This one database will add support for special GIS functions as well as CRS coordinate reference systems for supporting a wide range of map projections. Reusing it as a template for each project will get you up to speed faster.

##Linux and Mac OS X
First, become the postgres user:

    sudo su - postgres

Then allow yourself to connect to postgres:

    # allow your unix user to connect to postgres
    createuser osm # or your username
    # prompt: "Shall the new role be a superuser? (y/n)"
    y
   
Then create the template_postgis:

    # For PostGIS 1.5:
    POSTGIS_SQL_PATH=`pg_config --sharedir`/contrib/postgis-1.5
    
    # For PostGIS 1.4:
    POSTGIS_SQL_PATH=`pg_config --sharedir`/contrib/
    
    # Creating the template spatial database.
    createdb -E UTF8 template_postgis
    createlang -d template_postgis plpgsql # Adding PLPGSQL language support.
    
    # Allows non-superusers the ability to create from this template
    psql -q -d postgres -c "UPDATE pg_database SET datistemplate='true' WHERE datname='template_postgis';"
    
    # Loading the PostGIS SQL routines
    psql -q -d template_postgis -f $POSTGIS_SQL_PATH/postgis.sql
    psql -q -d template_postgis -f $POSTGIS_SQL_PATH/spatial_ref_sys.sql
    
    # Enabling users to alter spatial tables.
    psql -d template_postgis -c "GRANT ALL ON geometry_columns TO PUBLIC;"
    psql -d template_postgis -c "GRANT ALL ON spatial_ref_sys TO PUBLIC;"
    
    # If running PostGIS 1.5:
    psql -d template_postgis -c "GRANT ALL ON geography_columns TO PUBLIC;"
    
    # now switch back to your normal user
    exit

[SOURCE: Dane's tips, plus Windows »](http://dbsgeo.com/foss4g2010/html/configuring.html#config-linux-mac)

Schuyler say - Follow Dane's setup once, then:

`createdb -T template_postgis my_new_postgis_db_name`

Other sources, less helpful, only for debugging: [Aaron's tips here »](https://github.com/straup/postgis-tools) also [Tokumine's tips »](http://www.tokumine.com/2009/06/01/install-django-geodjango-postgresql-postgis-on-osx-leopard/)

Note: If you have a stubborn template_postgis database, [tips on removing »](http://blog.kimiensoftware.com/2011/03/postgresql-dropping-a-template-database-47)

Tips for [importing Natural Earth](https://github.com/straup/naturalearth-tools) data into PostGIS.

**Get SHPs into PosGIS**

`shp2pgsql -dID -s 900913 countyp020.shp county_geometries | psql -U esquire`

Note: 4326 is geographic. 900913 is web mercator. This the the input (existing) projection of the data.

**Exporting PostGIS geometries out to SHP shapefile format**

`pgsql2shp -u user_name -f path_to_shapefile_to_import.shp db_name destination_table`

**shp2pgsql HINTS**

[Further reading »](http://postgis.refractions.net/docs/ch04.html)

* -d drops the database table before creating a new one.
* -I creates a GiST index on the geometry column.
* -D uses the PostgreSQL "dump" format for the output data. 
* -s creates and populates the geometry tables with the specified SRID.
* -W Specify encoding of the input data (dbf file). When used, all attributes of the dbf are converted from the specified encoding to UTF8.

**psql HINTS**

[Further reading »](http://www.postgresql.org/docs/8.1/static/app-psql.html)

* -d Specifies the name of the database to connect to. This is equivalent to specifying dbname as the first non-option argument on the command line.
* -U Connect to the database as the user username instead of the default.

**Rename the columns:**

    ALTER TABLE tablename RENAME TO newtablename;

**RegEx for PostSQL quick prep insert**

Find (with GREP turned on in BBEdit):

`^(\d+)\t.+\t.+\t(.+)$`

Replace:

`UPDATE planet_osm_point SET country='\2' WHERE osm_id=\1;`

Then upload that file to Geo

Get into that database

`psql -U user_name`

_Describe the schema of that DB_

`\d+` Note: the plus gives the size of the table in KB.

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







## General setup for PostGIS

Evilness around PATH issues, and ROLES versus USERS.

First, I can successfully execute:

`sudo su - postgres`

But the next bit: 
# allow your unix user to connect to postgres

`createuser ohm` # or your username

I can only run that by specifying the full path:

`postgres$ /usr/local/pgsql/bin/createuser osm`

Yes, ubuntu should set this path up for you, but most systems don't so you need to add something like:

export PATH=/usr/local/pgsql/bin/:$PATH

in your ~/.bash_profile

or systemwide in 

/etc/profile

if ~/.bash_profile does not exist you can create it.

Do this for BOTH your unix user and the postgres user.

Or just do each time you switch to the postgres user (should ideally be only once):

`sudo su - postgres`

`export PATH=/usr/local/pgsql/bin/:$PATH`

`createdb ....`

Postgres permissions are quick strict by default, make tutorials quite difficult to write, and first steps with postgres always a big hassle till you get familiar with the errors (ugh). but security comes first.

Yes, should just work as copy and paste once you get your PATH configured.

That seems to kinda work, but... to run commands like "createdb" I have to wrap it in the same:

`postgres$  /usr/local/pgsql/bin/createdb -E UTF8 template_postgis`

yep, that works just as well.

Good to that point. But then totally bail on:

# Loading the PostGIS SQL routines
`psql -q -d template_postgis -f $POSTGIS_SQL_PATH/postgis.sql`

I end up in a > prompt that I have to Cnt-C out of. And that doesn't really work.

hmmm, not good.

Declaring the POSTGIS_SQL_PATH variable didn't seem to take.

try the full path rather then setting that variable:

Something like:

`psql -q -d template_postgis -f  /usr/local/pgsql/share/contrib/postgis.sql`

OR with more recent versions: 

`psql -q -d template_postgis -f  /usr/local/pgsql/share/contrib/postgis-1.5/postgis.sql`

`psql -q -d template_postgis -f  /usr/local/pgsql/share/contrib/postgis-1.5/postgis.sql > ah_shit.txt`

then look at the top of "ah_shit.txt" to see the problem

## Creating Indexes

Sometimes an additional index will make PostGIS much faster, besides the default geometry spatial index. This is useful for doing vector Rollcall index tiles and feature bundling in Tilestache. For each table used in the Rollcall:

    create index table_uniquekeys on table(uniquekey);

You'd reference them in the Rollcall as follows:

    "(SELECT ('county:'||geoid) AS id, the_geom AS geometry, COALESCE(ltv, -9999) AS ltv FROM counties LEFT OUTER JOIN client_data ON client_data.uniquekey = counties.geoid) AS stuff": "4-8",

##Loading OSM data

Example:

    osm2pgsql -smucK london.osm.bz2  -S default.style -U osm -d planet_osm

[Read more »](https://github.com/nvkelso/geo-how-to/wiki/osm2pgsql)


##Dumping, Restoring databases

_Useful for backing up or moving between machines._

* [pgdump](http://www.postgresql.org/docs/8.1/static/app-pgdump.html)

`pg_dump -C -v -U osm toner > toner_dump.sql`

    -C = create new copy of DB on the other end (might not be a good idea since this is PostGIS
    -v = verbose to track progress since these are big databases
    -U = username
    toner = database name
    > = pipe result
    toner_dump.sql = name of file to save the dump in

* [pgrestore](http://www.postgresql.org/docs/8.1/static/app-pgrestore.html)

`psql -d toner -U osm < toner_dump.sql`

#Changing the port Postgres is listening to:

http://stackoverflow.com/questions/9354122/how-to-install-postgresql-9-1-on-osx-lion

    sudo pico /etc/postgresql/8.4/main/postgresql.conf

#Restarting Postgres

http://www.psoft.net/HSdocumentation/sysadmin/pgsql_restart.html

Start PostgreSQL server:

    /etc/init.d/postgresql start

Stop PostgreSQL:

    /etc/init.d/postgresql stop

Restart PostgreSQL:

    /etc/init.d/postgresql restart

#Make sure Postgres is on the 5432 port and has the right access permissions:

* http://archives.postgresql.org/pgsql-novice/2008-11/msg00000.php
* http://www.cyberciti.biz/faq/psql-fatal-ident-authentication-failed-for-user/