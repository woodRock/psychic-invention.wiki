## 2020-08-22

Yesterday at my internship I had a meeting with Susi and Andrea. this was regarding the NZODN Data Ingestion. This involves ingesting a dataset to the GeoServer by Christmas. I will ingest one dataset as work experience. then once successful, I will be contracted to ingest each dataset afterwards.

The difficulty in ingesting data arises from multi-disciplinary data sets. For example, Seismic, Ecological, Weather. They each come with their own preferences for file formats and conventions. The project exists since Niwa must make a certain quota of their data available to the public.

Glenn, who works at Catalyst, was previously in charge of ingesting GIS data from Niwa into the NZODN. This work has an existing codebase written in Python for ingesting existing datasets.

(Optional) There is also a possibility of integrating an existing wellmapsrvdev02 Postgres server. This could be used to store the data on. GeoServer is a portal for storing files, and not an RDBMS.

## 2020-10-08

The NZODN ingestion project is off to a good start. Andrea and Susi joined me on teams to discuss the details of the job. The project consists of ingesting two datasets to a GeoServer application. Biology and CTD dataset. These have been discussed previously (at the workshop #1).

We now have a port of contact for the technical and scientific aspects of each dataset. For the Biology dataset, we have Dave Bowden (Scientist) and Glenn Wallbran (Technician). For the CTD we have Brett Grant (Scientist), and again Glenn. Additionally, should I have peripheral questions I can contact Susi (Geo-Physicist). Her availability is limited due to a voyage on the Tangora.

Andrea has suggested that I come into Niwa twice a week in order to make progress towards this project. Andrea is a Python developer and mentor to me, who will be able to provide guidance towards the best path forward. Ideally, I should meet the deadline of one ingested dataset by Christmas. Today I set up this Github repository to track my progress towards this goal.


## 26/06/20

Andrea, Susi and I had a meeting do discuss the progress towards the NZODN project. In this meeting we discussed the requirements for the project, and addressed the questions raised in #4.

### Data Analysis
- _CR\_finalforweb.csv_: points for all the datasets.
- _CR\_Classification_: normal geo tiffs.
- _final_single_taxon_ensembles_: two folders with 20 rasters.
- _CV_: confidence layer, probability of the observation being accurate.
- _HS_: habitat suitability, the likelihood a taxon lives where it was observed.

### Requirements
- Just need the data-set to be downloaded. A zip file o the whole data-set with a README.
- Should show up on the NZODN search engine.
- Includes the metadata for the research.
- Susi can provide the bounding box.
- Dave Bowden, will provide the finalized zip file, so make sure process is reproducible.
- Use `zip` for file compression, biologists have a preference for Windows operating system.

### Suggestions 
- A blob field in postgres, can be used to store a link to a directory for download.
- Use a script to replicate the database schema without data, use that as a testing platform.

### Issues raised
- Emailed Glenn to ask for the NZODN password for the wellimos postgresql.
- raised a ticked to get this password added to teampass
- raised a ticket to fix the psql installation on the wellimos server.
- plan to set up the database, copy a schema, use this as a testbed.
- enter the metadata the following week.

## 2020-11-03

### Meeting Notes
- The publish folder is owned by the robot user, suggests a dedicated service for uploading data. 
- Add a folder to `data/niwa/publish` called bio, with r and x permissions 
- job opportunity with Python - Ask Andrea. Web portal clone for the Pacific Islands. Copy of an Australian system (similar to NZODN)
- Move the folder manually with help from the ID, just for this use case. Another solution will be required further down the track.

### Kevin Mackay

We spoke to Kevin to clarify the specifications required for the GeoNetwork [catalogue](https://nzodn.nz/geonetwork/). All that is required is the URL for WMS and WFS. Kevin described the downloading as a blackbox, likely to be handled by the [GeoServer](https://nzodn.nz/geoserver/web/). We now have an account on the metadata catalogue, this can be used to create entries. These entries are not visible to the public, until we change the permissions. 

### Service Desk

We spoke the the service desk regarding our ticket #8. The lack of documentation for the NZODN service provided by an third-party vendor is not ideal. We are making direct changes to a production server. The only backup available is to restart the entire server (which can take a couple of days). However, for now we will be granted sudo access to use the `robot` user on the `wellimos` server.

## 2020-11-12

- Learn how GeoServer is set up on the Wellmos server. It is an open-source application written in Java.
- Write documentation for how the NZODN, GeoSever, GeoNetwork, has been set up.
- Make a diagram to explain the NZODN workflow 
- Fix bounding for GeoServer + GeoNetwork. No longer goes across the entire map.
- Transformed the West bounding box to show as one box on the same screen 
- Updating the versions of the open-source software that NZODN uses.

## 2020-12-17

- The rasters did no have projections set, so the zipfile needs to be updated
- same folder as previous, needs to be moved to the publish directory when updated
- raise a ticket for the security exploit on the GeoServer page
- add a geometry polygon representing the bounding box to the `bio.biological_map` table 
- use MakeEnvelope to insert a rectangular polygon
- min(long), min(lat), max(long), max(lat)
- need to make a business to invoice NIWA for work

## 2021-01-28
- data updates constantly
- CTD data is a good example
- Uses a CRON job to migrate data to NZODN
- register as a private individual, invoice for GST, use the same IRD number
- locate the data on the network (internal or external) 
- Di-militarized Zone (DMZ)
- Brett Grant is the key person for this dataset
- PGPass can be used to connect to a database in the script 
- Set an environment variable in the script with the password in it
- CRON job runs as a non-standard user, may not have a home directory, use the environment variable
- look into the existing CRON job
- use logs for debugging, echo output for CRON to a log file
- `2 10 * * *` - minutes hours days weeks months
- it may not necessarily pick up all the environment, hard code all file paths in full
- credentials for the database for testing purposes
- update `pg_hba.conf` so we can connect from central to NZODN and vice versa
- CRON job is on the wellimos server, the data is _pulled_ not _pushed_.
- aim for end of April - **BEFORE** the end of the financial year
- email Glenn, how to add Filters (i.e., Temporal Extent, Depth) on NZODN

![Diagram for Flow of Data with Cron Job](https://imgur.com/a/qE0ySUX)

```puml
@startuml

rectangle SourceData <<Mooring>>
database Local <<Field>>
database Central <<Niwa>>
database NZODN <<Welimos>>

SourceData -> Local : ingested
Local -> Central : automated
Central -> NZODN : CRON job

@enduml
```


