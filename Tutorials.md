## Installing Imposm Using Postgres.app and osm-bright from MapBox
From: Nate Irwin and Mamata Akella National Park Service

## Clone MapBox OSM-Bright GitHub project

    cd /Development
    git clone https://github.com/mapbox/osm-bright.git
    
2. Change db_conf in imposm-mapping.py to:

    db_conf = Options(
    db='osm',
    host='localhost',
    port=5432,
    user='npmap',
    password='Web mapping for the NPS!',
    sslmode='allow',
    prefix='osm_new_',
    proj='epsg:900913',
    )

## Install imposm

1. Install psycopg2:

    sudo easy_install psycopg2

2. Install tokyo-cabinet, geos, and protobuf:

    brew install tokyo-cabinet geos protobuf

3. Install imposm:
    
    sudo easy_install imposm

## Install Postgres and PostGIS 2

1. Download from Postgres.app website

## Update pg_hba.conf: 

1. Put this text at the bottom of the /Applications/Postgres.app/Contents/MacOS/share/pg_hba.conf file, replacing the sample text that is already there:

    # Put your actual configuration here
    # ----------------------------------
    #
    # If you want to allow non-local connections, you need to add more
    # "host" records.  In that case you will also need to make PostgreSQL
    # listen on a non-local interface via the listen_addresses
    # configuration parameter, or via the -i or -h command line switches.
    
    local   all             postgres                                trust
    
    # TYPE  DATABASE        USER            ADDRESS                 METHOD
    
    # "local" is for Unix domain socket connections only
    local   all             all                                     trust
    # IPv4 local connections:
    host    all             all             127.0.0.1/32            trust
    # IPv6 local connections:
    host    all             all             ::1/128                 trust

## Create DB

1. Run the following script in Terminal, one line at a time (we tried this as a script, but it was failing so we tried one line at a time and it worked):

    set -xe
    createuser -U npmap --no-superuser --no-createrole --createdb osm
    createdb -U npmap -E UTF8 -O osm osm
    psql -d osm -f /Applications/Postgres.app/Contents/MacOS/share/contrib/postgis-2.0/postgis.sql
    psql -d osm -f /Applications/Postgres.app/Contents/MacOS/share/contrib/postgis-2.0/spatial_ref_sys.sql
    echo "ALTER TABLE geometry_columns OWNER TO osm; ALTER TABLE spatial_ref_sys OWNER TO osm;" | psql -d osm
    echo "ALTER USER osm WITH PASSWORD 'osm';" | psql -d osm
    echo "host	osm	osm	127.0.0.1/32	md5" >> /Applications/Postgres.app/Contents/MacOS/share/pg_hba.conf
    set +x
    echo "Done. Don't forget to restart postgresql!"
    
## Load the data

1.  Download the necessary OSM files from download.geofabrik.de

2.  Change directory.  We downloaded the osm-bright template from MapBox so our imposm-mapping.py lives there.  We modified the script to extract the features we want. 
    cd /Development/osm-bright

3.  To load multiple OSM downloads into one database, first read in the data (one download at a time):
    imposm -U npmap -d osm -m imposm-mapping.py --read --merge-cache ~/Downloads/us-midwest.osm.pbf

4.  Next, write the data stored in the cache to the OSM database:
    imposm -U npmap -d osm -m imposm-mapping.py --write --optimize --deploy-production-tables

5.  If you are only reading and writing in one download extract, you can combine commands:
    imposm -U npmap -d osm -m imposm-mapping.py --read --write --optimize --deploy-production-tables ~/Downloads/us-northeast.osm.pbf
    
