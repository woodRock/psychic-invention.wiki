# NZODN

[NZODN](https://nzodn.nz/), is a web application that can be used to display and download spatial data and scientific research. This software utilizes multiple components to accomplish this. Those components are:

- [PostgreSQL](https://www.postgresql.org/docs/13/app-psql.html) - a Relational Database Management System.
- [GeoServer](http://geoserver.org/) - a user interface to configure and host a Web Map Service.
- [GeoNetwork](https://geonetwork-opensource.org/) - a user interface to configure and host a Metadata Catalogue.

## Components

We discuss each of those components in greater detail below. Including definitions, background, and their specific role in the NZODN worflow.

### Zip Folder

The zip folder contains the public-facing data that can be downloaded. We store this in the `/data/niwa/publish/ directory. This exposes that data to the public at the URL `nzodn.nz/data/<path-to-file>`. Take for example the [bio](nzodn.nz/data/bio/bio.zip) zip, notice the URL `nzodn.nz/data/bio/bio.zip`. Where `bio/bio.zip` is the path to the file from the publish directory.

### PostgreSQL

[_PostgreSQL_](https://postgresql.org/about/licence) is a free and open-source relational database management software. We use the [_Postgis_](https://postgis.net/) extension to add support for spatial data to Postgres. This extension follows the SQL specification from the [Open Geospatial Consortium](https://en.wikipedia.org/wiki/Open_Geospatial_Consortium). We use this table to store the geo-spatial data shown on the map and to store the file path and URL for the download data.

### GeoServer 

[GeoServer](http://geoserver.org/) is an open-source tool developed using Java. It provides a user interface to create web map services that connect to databases, with interoperability with PostgreSQL. It publishes data from any major spatial data source using open standards published by the Open Geospatial Consortium. A map service can be accessed using many libraries, such as [Leaflet](https://leafletjs.com/). 

### GeoNetwork

[GeoNetwork](https://www.geonetwork-opensource.org/) is a catalogue application for managing spatially referenced resources. It stores the metadata for each data set we see on NZODN. This includes a variety of information, such as copyrights, attributions, abstracts, etc... A metadata record on the GeoNetwork points to a GeoServer WMS.

### NZODN

[NZODN](https://nzodn.nz/), is a fork of the open-source [https://github.com/aodn](https://github.com/aodn). This utilizes open-source tools with best practise OGC standards to create a web portal to freely access research data. It allows the research community to search for useful resources to further their own work. Including the ability to download subsets (i.e., temporal, geographical extents) of a larger dataset.

### System Diagram

![NZODN Diagram](https://user-images.githubusercontent.com/18411037/101867619-72394100-3be0-11eb-92e3-76085fc3a9a8.png)