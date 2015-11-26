# Data sources
 * http://wiki.openstreetmap.org/wiki/Databases_and_data_access_APIs

## As download

Either complete or as extract by region.

### General

 * http://learnosm.org/en/osm-data/getting-data/

### Planet.osm
Every week a dump of the entire current OSM dataset is saved in different formats. There are extracts for different regions separately on mirror servers available. 

Various tools are available to cut the Planet file up into smaller areas if required. 

Differences between the live OSM data and the planet dump are also published each minute as changeset.

 * http://wiki.openstreetmap.org/wiki/Planet.osm

### GeoFabrik
Could drill down to federal state but not deeper. Several formats like pbf, shp, geojson etc for direct download.
You can also show and download older extracts by date.

 * http://download.geofabrik.de/
  * http://download.geofabrik.de/europe/germany/sachsen-latest.osm.pbf
  * http://download.geofabrik.de/europe/germany/sachsen-latest.shp.zip

*Comment:* Could try to scrape drill down structure, to provide catalog as tree where OSM importer can start on a selected tree node.

### BBBike
Could search for country, region, city, or address. Can also draw bounding box. Restricted to 24,000,000 qkm2 resp. file size of 768 MB. Link of extracted data is sent by e-Mail, as extraction can take up 7 minutes.

 * http://extract.bbbike.org/
  * http://extract.bbbike.org/extract.html

*Comment:* When using own mail server and nightly cron job, this could work. Or when just uploading the result.

### Metro extracts
Query by city or region name (region works only for USA, Germany supports only cities). Download as pbf, osm.xml, shp, geojson.

 * https://mapzen.com/data/metro-extracts 
  * https://s3.amazonaws.com/metro-extracts.mapzen.com/leipzig_germany.osm.pbf
  * https://s3.amazonaws.com/metro-extracts.mapzen.com/leipzig_germany.osm.bz2
  * https://s3.amazonaws.com/metro-extracts.mapzen.com/leipzig_germany.osm2pgsql-shapefiles.zip
  * https://s3.amazonaws.com/metro-extracts.mapzen.com/leipzig_germany.osm2pgsql-geojson.zip

### Gisgraphy Downloads
 * Gisgraphy is a free opensource framework based on Openstreetmap, Geonames (http://www.geonames.org/) and Quatroshapes (http://quattroshapes.com/) data
 * freely available
 * 34 Milions of house numbers; 76 millions of streets; 7 millions of Pois; 4.3 millions of cities; 216 000 shapes of cities
 * Splited by country, updated every months
 * Due to people that have abused / hacked the service, only PBF are available. CSV files are curently unavailable.
 * http://download.gisgraphy.com/
 * https://github.com/gisgraphy/gisgraphy

### Others
 * http://openstreetmapdata.com/
 * http://ftp5.gwdg.de/pub/misc/openstreetmap/
 * http://www.mantlik.cz/tracker/

## As API access

### Main API
Return only very small areas < 0.25deg square and thus should only be used by editors.
 * http://wiki.openstreetmap.org/wiki/API_v0.6

### Extended API (XAPI)
The Xapi servers allow OSM data to be downloaded in XML format for a given region of the globe, *filtered by tag*. Xapi will return quite larger areas (*city level*) of the globe if requested, which makes it different to the standard OSM API.

Overpass API now has a XAPI Compatibility Layer. It supports most XAPI queries, as well as its own, more extensible query language. 

 * http://wiki.openstreetmap.org/wiki/XAPI

### Overpass-API
Allows quite complex queries on larger areas. Overpass API is most useful when the amount of data needed is only a selection of the data available in the region. It is impossible to give an ETA while downloading. And the dynamically generated files from Overpass API typically take longer to generate and download than downloading existing static extracts of the same region.

 * http://www.overpass-api.de/
 * https://github.com/drolbr/Overpass-API
 * http://wiki.openstreetmap.org/wiki/Overpass_API
 * http://wiki.openstreetmap.org/wiki/Overpass_API/Language_Guide
 * http://stackoverflow.com/questions/25583551/overpass-api-query-nodes-with-substring-in-any-tag
 * https://github.com/drolbr/Overpass-API/issues/59
 * http://wiki.openstreetmap.org/wiki/DE:Overpass_API/Beispielsammlung
 * http://overpass-turbo.eu/

# Metadata sources

Currently, we have about 4.6 millions objects tagged as 'amenity', 1.2m as 'leisure' and 0.5m as 'tourism'.
So extracting all existing tags from the features might be to expensive. Thus it should be better to use existing taxonomies resp. provided tag (statistical) data from others.

## General
 * Categorization by OSM object type: Node, Way, Relation
 * Search configuration
  * by key
  * by value
  * by tag (= key-value combination)
  * complex expressions over keys and values

## TagInfo
### General
 * http://taginfo.openstreetmap.org/
 * http://wiki.openstreetmap.org/wiki/Taginfo/Sites
 * http://taginfo.openstreetmap.org/about
 * http://taginfo.openstreetmap.org/sources

### Download
 * http://taginfo.openstreetmap.org/download

### API
 * http://taginfo.openstreetmap.org/taginfo/apidoc
 * http://taginfo.openstreetmap.org/taginfo/apidoc#api_4_keys_all
 * http://taginfo.openstreetmap.org/api/4/keys/all?page=1&rp=10&filter=in_wiki&sortname=key&sortorder=asc

### UI
 * http://taginfo.openstreetmap.org/keys/amenity#values

### Projects
 * https://taginfo.openstreetmap.org/projects/nominatim#tags

## GeoNames
 * Access: http://www.geonames.org/export/
  * Web Service: http://www.geonames.org/export/ws-overview.html
  * Download: http://download.geonames.org/export/dump/
  * Java Client 2 Web Service: http://www.geonames.org/source-code/
   * http://www.geonames.org/source-code/javadoc/
 * Other Tools:
  * http://sourceforge.net/p/topomapcreator/wiki/GeonamesToShapeTool/
  * https://pypi.python.org/pypi/geonames/

## LinkedGeoData Data Set
 * http://linkedgeodata.org/Datasets

## Static tag / value categorization
 * https://wiki.openstreetmap.org/wiki/Map_Features

# Query / Extraction
 * Overpass Query Language: http://wiki.openstreetmap.org/wiki/Overpass_API/Language_Guide
  * demo: http://overpass-turbo.eu/
 * Nominatim: http://nominatim.openstreetmap.org/
  * http://wiki.openstreetmap.org/wiki/Nominatim
  * search OSM data by name and address and to generate synthetic addresses of OSM points (reverse geocoding)
  * examples
   * by address: http://nominatim.openstreetmap.org/search/Unter%20den%20Linden%201%20Berlin?format=json&addressdetails=1&limit=1&polygon_svg=1
   * Reverse (e.g. by geo coordinates): http://nominatim.openstreetmap.org/reverse?format=xml&lat=52.5487429714954&lon=-1.81602098644987&zoom=18&addressdetails=1
  * http://wiki.openstreetmap.org/wiki/Nominatim_usage_policy
  * several (commercial) providers
 * LinkedGeoData: http://linkedgeodata.org/About
  * REST: http://linkedgeodata.org/OnlineAccess/RestApi?v=1267
  * SparQL: http://linkedgeodata.org/OSM

# Libraries / Tools

| Name | License | Code  | Description | dependencies | Link |
|osm4j|LGPL|Java|Data Processing|-|http://www.topobyte.de/projects/osm4j/index.html|
|Gisgraphy|LGPL|Java|Geocoding/reverse geocoding, fulltextsearch, find nearby webservices and importers for osm data|-|https://github.com/gisgraphy/gisgraphy|
|OSMemory|LGPLv3|Java|Library for validators with o5m fast reader. It loads data to memory that allow to use osm data without PostgreSQL|JTS|https://github.com/alex73/OSMemory|
|OSMonaut|MIT|Java|Parser for binary OSM files that always returns complete entities|-|https://github.com/MorbZ/OSMonaut|
|Osmosis|?|Java|Data Processing|-|http://wiki.openstreetmap.org/wiki/Osmosis|
|OSM common|ASL2|Java|Overpass, Nominatim, Change set servers; osm.xml parsing and processing; etc.|-|https://github.com/kodapan/osm-common| 
|libOSM|GPL|Java|Framework with plugins for fileformats|osmosis|https://github.com/Jean-Emile/libosm|
|BasicOSMParser|GPLv3|Java|A XML data parser to manipulate OSM objects in Java, also able to do CSV exports|-|https://github.com/PanierAvide/BasicOSMParser|

Currently I would prefer osm4j, the order in the table is done by current preference (and regarding license).

# Workflow

## Selection

### Use currently zoomed map
 * get current bounding box
 * stop, when bounding box is too large (how to determine this?) and would lead to a long running request and ask the user to choose a smaller bounding box

### Explicitly select geopolitical entity
 * select geopolitical entity either in context of bounding box or without bounding box, i.e. countries, federal states, districts etc.
 * these entities can be fetched e.g. from GeoNames for the current bounding box or world wide
 * entities must be shown as depending comboboxes (e.g. state -> federal states -> cities -> districts -> ...)

### Explicitly select bounding box on map
 * same as 'Use currently zoomed map' but just with selection tool on map

# Loading strategies
 * when bounding box is large resp. the selection matches an entity for which a static OSM export is available, then download this (packed) OSM export and work with that locally (instead of using remote API query calls) (even when the selection is smaller, it could be sensible to download the next matching OSM export and do the reduction on it)
 * loading strategy can also be applied to loading existing metadata

## Metadata 
 * provide form to select/unselect tags (preview in map required?)
### Static variant
 * Load possible keys and values from TagInfo and pre-fill combo boxes in search form (maybe with additional combo boxes for semantic groups as statically provided by Map_Features wiki page)
### Dynamic variant
 * retrieve all tags and values of all features in context of current bounding box / entity (this could be an expensive query when the bounding box is big and the data isn't yet available 
    
## Import
 * import all features having at least one of the selected tags
