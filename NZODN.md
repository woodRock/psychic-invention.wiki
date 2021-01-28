# NZODN

![NZODN Diagram](https://user-images.githubusercontent.com/18411037/101867619-72394100-3be0-11eb-92e3-76085fc3a9a8.png)

### Zip Folder

The zip folder contains the public-facing data that can be downloaded. We store this in the `/data/niwa/publish/ directory. This exposes that data to the public at the URL `nzodn.nz/data/<path-to-file>`. Take for example the [bio](nzodn.nz/data/bio/bio.zip) zip, notice the URL `nzodn.nz/data/bio/bio.zip`. Where `bio/bio.zip` is the path to the file from the publish directory.

### PostgreSQL

[_PostgreSQL_](https://postgresql.org/about/licence) is a free and open-source relational database management software. We use the [_Postgis_](https://postgis.net/) extension to add support for spatial data to Postgres. This extension follows the SQL specification from the [Open Geospatial Consortium](https://en.wikipedia.org/wiki/Open_Geospatial_Consortium). We use this table to store the geo-spatial data shown on the map and to store the file path and URL for the download data.

### GeoServer 

[GeoServer](http://geoserver.org/) is an open-source tool developed using Java. It provides a user interface to create web map services that connect to databases, with interoperability with PostgreSQL. It publishes data from any major spatial data source using open standards published by the Open Geospatial Consortium. A map service can be accessed using many libraries, such as [Leaflet](https://leafletjs.com/). 

### GeoNetwork

[GeoNetwork](https://www.geonetwork-opensource.org/) is a catalogue application for managing spatially referenced resources. It stores the metadata for each data set we see on NZODN. This includes a variety of information, such as copyrights, attributions, abstracts, etc... A metadata record on the GeoNetwork points to a GeoServer WMS.

### NZODN

[NZODN](https://nzodn.nz/), is a fork of the open-source [https://github.com/aodn](https://github.com/aodn). This utilizes open-source tools with best practise OGC standards to create a web portal to freely access research data. It allows the research community to search for useful resources to further their own work. Including the ability to download subsets (i.e., temporal, geographical extents), of a larger dataset.

## CRON Jobs Data Flow

This is the flow of the data for research projects such as CTD and Mooring data. The information is recorded on a regular interval by sensors, for example, a Mooring. This is stored on a database on a local machine. That is then transferred to Niwa's central database, which aggregates all the field data into a single place. We then construct a cronjob, which ensures the NZODN Postgres database is updated each day, with the most recent data.

![CRON Jobs Data Flow Diagram](https://user-images.githubusercontent.com/18411037/106079425-10c23700-617a-11eb-8cd9-c2f215e4569e.png) 