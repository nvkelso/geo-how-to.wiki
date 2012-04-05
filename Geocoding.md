This is the one hard part about going open source geo.

### Web services:

* [Yonder](http://yonder.aaronogle.com/) - Compare geocoding results from multiple providers.
* [GeoPy](http://code.google.com/p/geopy/) - Python library has a Yahoo and some opensource options.
* [https://github.com/straup/js-geocoder](https://github.com/straup/js-geocoder)
* [https://github.com/straup/js-geolocation](https://github.com/straup/js-geolocation)
* [https://github.com/straup/js-reversegeocoder](https://github.com/straup/js-reversegeocoder)
* [Edina Unlock](http://unlock.edina.ac.uk/home/) - Excels with historic places but also uses modern UK data, and global modern places via GeoNames.org and Natural Earth.

### Open source tools:

* [twofishes](https://github.com/foursquare/twofishes) - A coarse splitting geocoder in scala, based primarily on geonames data, from Foursquare by David Blackman. Primarily GeoNames.org data.
* [pySHPgeocode](https://github.com/gka/pyshpgeocode) - This Python package reverse geocodes data points to shapefile regions. It is developed primarily for assigning administrative region codes to a set of geo coordinates (in standard latitude/longitude). All you need is a shapefile of the regions you want to geocode to.
* [OSM Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim) - Used in OpenStreetMap, tied to OSM data.
* [OSM Imposm.geocoder](http://imposm.org/docs/imposm.geocoder/latest/) - Optimized for German addresses.
* [MapQuest's version of Nominatim](http://open.mapquestapi.com/nominatim/) - Warning, assumes USA addresses.
* [GeoCommons GeoCoder](http://github.com/geocommons/geocoder) - an open-source Geocoder using open data mostly just for the US using Census geography files
* [Gisgraphy](http://www.gisgraphy.com/) - an open-source Geocoder using open data

###Not a batch geocoder, but useful:

* [http://aaronland.info/iamhere/](http://aaronland.info/iamhere/) - Decimal degrees, DDMMSS, geohash, and WOE ID place reverse geocode.
* [Geonames Reverse Geocoder services list](http://www.geonames.org/export/reverse-geocoding.html)

###What's in a location?###

Location Types:

* **Street Address:** - An address consists of a street number, a street name, and a quadrant (NE, NW, SE, SW). The address number and street name are required. 

     _Example: 441 4th ST NW_ 

     _Input, gazetter: in a point XY, matches free text to points, polys, or street segment lines with addy ranges._

     _Result: New point location. The NAME normalized version of the address, including City, State, [Country], and ZIP+[4]. Optional: aggregated form placed back onto the POLYs/POINTS/etc used for matching._

* **Intersection:** - An Intersection consists of two streets.

     _Example: 14th ST NW and Pennsylvania Avenue NW, or 14th ST NW & Pennsylvania Avenue NW, or 16th ST NW over Military RD NW, or Military RD NW under 16th ST NW_

     _Input, gazetter: a point XY, matches free text to points, polys._

     _Result: New point location. The NAME normalized version of the intersection. Optional: aggregated form placed back onto the POLYs used for matching._

* **Block:** - A block consists of a street and any other cross streets. 

     _Example:  4th ST NW from D Street NW to E Street NW or 400 Block of 4th St NW_ 

     _Input, gazetter: a point XY or line segment, matches free text to points, polys, or street segment lines with addy ranges._

     _Result: New point location at mid zooms, new lines at high zooms, now with NAME normalized form and uniqueID added to their attributes. Optional: aggregated form placed back onto the POLYs/LINES/PTS used for matching._

* **Place, POI Names:** - A place name consists of common place names (neighborhoods etc.) and public/institutional building names. 

     _Example:  "White House" or "Dupont Circle" or "Wilson Building" or "Wilson High School" or "Woodrow Wilson House"_ 

     _Input, gazetter: a point XY or polygon, matches free text to points, polys._

     _Result: New points, now with NAME normalized form and uniqueID added to their attributes. Optional: aggregated form placed back onto the POLYs/PTS used for matching._

* **Cities:** - Both incorporated and unincorporated. Usually disambiguated with as a city-state pair, also a country context.

     _Example:  "Washington, DC" with context being USA._

     _Input, gazetter: a point XY or polygon, matches free text to points, polys._

     _Result: New points or same points that went in, now with NAME normalized form and uniqueID added to their attributes. Optional: aggregated form placed back onto the POLYs used for matching._

* **Zipcodes:** - Used for postal routing. Often point in polygon tests result in the name of the polygon being added to the point attribute columns.

     _Example:  "95501" with context being USA._

     _Input, gazetter: a point XY or polygon, matches free text to points, polys._

     _Result: New points or same points that went in, now with ZIP normalized form added to their attributes. Optional: aggregated form placed back onto the POLYs used for matching._

* **States, counties, countries:** - Other administrative units. 

     _Example:  "Humboldt County, California" with context being USA._
     _Example:  "California" with context being USA._
     _Example:  "United States" with context being Planet Earth._

     _Input, gazetter: a point XY or polygon, matches free text to points, polys._

     _Result: New points or same points that went in, now with NAME normalized form added to their attributes. Optional: aggregated form placed back onto the POLYs used for matching._

![Tile Previews](https://github.com/nvkelso/geo-how-to/raw/master/images/location_types_dc_gis_master_address_repo.png)

Image source: [DC MAR](http://dcatlas.dcgis.dc.gov/mar/)
