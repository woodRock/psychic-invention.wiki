## 2020-08-22 - First Meeting

**Time:** 12:00 - 12:30, 
**Location:** Niwa
Attendees: Andrea, Glen, Susi and Jesse

Yesterday at my internship I had a meeting with Susi and Andrea. this was regarding the NZODN Data Ingestion. This involves ingesting a dataset to the GeoServer by Christmas. I will ingest one dataset as work experience. then once successful, I will be contracted to ingest each dataset afterwards.

The difficulty in ingesting data arises from multi-disciplinary data sets. For example, Seismic, Ecological, Weather. They each come with their own preferences for file formats and conventions. The project exists since Niwa must make a certain quota of their data available to the public.

Glenn, who works at Catalyst, was previously in charge of ingesting GIS data from Niwa into the NZODN. This work has an existing codebase written in Python for ingesting existing datasets.

(Optional) There is also a possibility of integrating an existing wellmapsrvdev02 Postgres server. This could be used to store the data on. GeoServer is a portal for storing files, and not an RDBMS.

## 2020-10-08 - In-person Meeting

**Time:** 12:00 - 12:30, 
**Location:** Niwa
Attendees: Andrea, Susi and Jesse

The NZODN ingestion project is off to a good start. Andrea and Susi joined me on teams to discuss the details of the job. The project consists of ingesting two datasets to a GeoServer application. Biology and CTD dataset. These have been discussed previously (at the workshop #1).

We now have a port of contact for the technical and scientific aspects of each dataset. For the Biology dataset, we have Dave Bowden (Scientist) and Glenn Wallbran (Technician). For the CTD we have Brett Grant (Scientist), and again Glenn. Additionally, should I have peripheral questions I can contact Susi (Geo-Physicist). Her availability is limited due to a voyage on the Tangora.

Andrea has suggested that I come into Niwa twice a week in order to make progress towards this project. Andrea is a Python developer and mentor to me, who will be able to provide guidance towards the best path forward. Ideally, I should meet the deadline of one ingested dataset by Christmas. Today I set up this Github repository to track my progress towards this goal.


## 2020-10-26 - In-person Meeting

**Time:** 12:00 - 12:30, 
**Location:** Niwa
Attendees: Andrea, Susi and Jesse

Andrea, Susi and I had a meeting do discuss the progress towards the NZODN project. In this meeting, we discussed the requirements for the project and addressed the questions raised in #4.

Data Analysis:
- _CR\_finalforweb.csv_: points for all the datasets.
- _CR\_Classification_: normal geo tiffs.
- _final_single_taxon_ensembles_: two folders with 20 rasters.
- _CV_: confidence layer, the probability of the observation is accurate.
- _HS_: habitat suitability, the likelihood a taxon lives where it was observed.

Requirements:
- Just need the data-set to be downloaded. A zip file o the whole data-set with a README.
- Should show up on the NZODN search engine.
- Includes the metadata for the research.
- Susi can provide the bounding box.
- Dave Bowden, will provide the finalized zip file, so make sure process is reproducible.
- Use `zip` for file compression, biologists have a preference for Windows operating system.

Suggestions:
- A blob field in postgres, can be used to store a link to a directory for download.
- Use a script to replicate the database schema without data, use that as a testing platform.

Issues raised:
- Emailed Glenn to ask for the NZODN password for the wellimos postgresql.
- raised a ticked to get this password added to teampass
- raised a ticket to fix the psql installation on the wellimos server.
- plan to set up the database, copy a schema, use this as a testbed.
- enter the metadata the following week.

## 2020-11-03

**Time:** 12:00 - 12:30, 
**Location:** Microsoft Teams
Attendees: Andrea, Kevin, Susi and Jesse

Notes:
- The publish folder is owned by the robot user, suggests a dedicated service for uploading data. 
- Add a folder to `data/niwa/publish` called bio, with r and x permissions 
- job opportunity with Python - Ask Andrea. Web portal clone for the Pacific Islands. Copy of an Australian system (similar to NZODN)
- Move the folder manually with help from the ID, just for this use case. Another solution will be required further down the track.

Kevin Mackay (afterward):
We spoke to Kevin to clarify the specifications required for the GeoNetwork [catalogue](https://nzodn.nz/geonetwork/). All that is required is the URL for WMS and WFS. Kevin described the downloading as a blackbox, likely to be handled by the [GeoServer](https://nzodn.nz/geoserver/web/). We now have an account on the metadata catalogue, this can be used to create entries. These entries are not visible to the public until we change the permissions. 

Service Desk:
We spoke the service desk regarding our ticket #8. The lack of documentation for the NZODN service provided by a third-party vendor is not ideal. We are making direct changes to a production server. The only backup available is to restart the entire server (which can take a couple of days). However, for now, we will be granted sudo access to use the `robot` user on the `wellimos` server.

## 2020-11-12 - In-person Meeting

**Time:** 12:00 - 12:30, 
**Location:** Niwa
Attendees: Andrea, Susi and Jesse

Notes:
- Learn how GeoServer is set up on the Wellmos server. It is an open-source application written in Java.
- Write documentation for how the NZODN, GeoSever, GeoNetwork, has been set up.
- Make a diagram to explain the NZODN workflow 
- Fix bounding for GeoServer + GeoNetwork. No longer goes across the entire map.
- Transformed the West bounding box to show as one box on the same screen 
- Updating the versions of the open-source software that NZODN uses.

## 2020-12-17 - In-person Meeting

**Time:** 12:00 - 12:30, 
**Location:** Niwa
Attendees: Andrea, Susi and Jesse

Notes:
- The rasters did no have projections set, so the zipfile needs to be updated
- same folder as previous, needs to be moved to the publish directory when updated
- raise a ticket for the security exploit on the GeoServer page
- add a geometry polygon representing the bounding box to the `bio.biological_map` table 
- use MakeEnvelope to insert a rectangular polygon
- min(long), min(lat), max(long), max(lat)
- need to make a business to invoice NIWA for work

## 2021-01-28 - Teams Meeting

**Time:** 12:00 - 12:30, 
**Location:** Microsoft Teams
Attendees: Andrea, Susi and Jesse

Notes:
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
- aim for the end of April - **BEFORE** the end of the financial year
- email Glenn, how to add Filters (i.e., Temporal Extent, Depth) on NZODN

## 2021-02-10

**Time:** 12:00 - 12:30, 
**Location:** Microsoft Teams
Attendees: Andrea, Kevin, Susi and Jesse

Questions to consider:
- [x] Where can the data be stored if not on ftp server? 
- [x] sftp seems to be the solution, who would need access (requires a private key and IT to set it up)
- [x] This is the location where we would pull the data from.
- [x] Folder should be name meaningful, such as “Oceanographic_CTD” 
- [x] Dat2 is a simple text file in the same structure as DAT3, which the mooring CTD data are in.

Notes:
- NZODN crashed, will raise ticket to restart the Apache/GeoServer/GeoNetwork services on the server
- As soon as this is fixed Susi will publish the dataset
- NIWA is stopping using FTP, moving to SFTP for a security reasons
- find the existing cronjob, and see how it connects to the FTP currently, `katipo` - server it is passed from
- look into cronjobs that can run an SFTP transfer
- we need a generic account, with a private/public account, store keys in `.ssh` directory
- `ssh-copy-id` the key to `katipo`, then run `sftp` rather than `ftp`.
- similar to the tutorial described [here](https://www.ssh.com/ssh/copy-id)
- request a dedicated user in a ticket to IT, rather than using the `robot`
- Brett has an automated script that spits a copy on to the `FTP` server
- He needs clarification on how to set up a keys, to automate the transfer to the `SFTP`
- batch-jobs of that transfer for historic dataset, and also ingest new data 
- there are several staff how may be trying to copy the data to the `SFTP`
- currently only the file that needs to be ingested, gets written to `FTP`
- perhaps, meeting with IT on `FTP` versus `SFTP`
- `sudo` into the `robot` user, check the `crontab`, and see what script is being run once a day
- `/home/robot/aodn/import/mooring/bin/loadMooringData.sh`
- error trapping technique to `.dat2` and `.dat3` to check for formatting
- `.dat3` latitude / longitude is on the third line, first entry, in minutes and degrees format
- use a checksum to check for impartial transfer 
- files will not disappear on the mooring end, if they have not been ingested
- I need root privileges to `root` or move the cronjob to be run on the `robot` crontab
- look into the `loadMooringData.sh` and `loadAllMooringData.sh` to see how the FTP and PSQL parts of these scripts works.
- write the first invoice by the mid-March

Questions:
- [x] Do we need time window, depth window, or else as they are for the fishery mooring data? (discussion)
- [x] Locations are in the header of the single CTD data. How are they getting on the map? (Kevin, Brent, Jesse)
- [x] What in NZODN is “NIWA-Water column and CTD data around New Zealand”? (Kevin)

## 2021-03-01 - Teams Meeting

**Time:** 12:00 - 12:30, 
**Location:** Microsoft Teams
Attendees: Andrea, Susi and Jesse

Notes:
- The SFTP server was called `NZODN@sftp.niwa.co.nz`. This is within the NIWA firewall. So a VPN or internal connection is required. 
- De-Militarized Zone (DMZ) for all `niwa.co.nz` domains.
- @Susi has started writing the contract, she will get me to fill out the details when she is ready.
- Can go to Niwa in person over the mid-trimester break. 
- Open Source: Discuss within @Brent and read contact with Niwa. 
- Andrea is attending a conference from home for the week.

## 2021-03-26 - Teams Meeting

**Time:** 12:00 - 12:30, 
**Location:** Microsoft Teams
Attendees: Andrea, Susi and Jesse

Notes:

- Andrea - Upload public key.
- Log rotate is a command-line utility in Linux that can be used to rotate log files.
- Once I have access the CTD data should be on the SFTP server.
- Susi it stretched for time, between now and the end of April. We need to get the first data set in properly before then.
- Next: Meet next Thursday 1st April from 10.00am - 10.30am.

## 2021-03-30 - Teams Meeting
**Time:** 12:00 - 12:30, 
**Location:** Microsoft Teams
Attendees: Susi and Jesse

Notes:
- Ask Brent --> IP (ownership) of side projects. Susi is 98% sure this not the case. 
- Google, Oracle, Supreme Court case. 
- Indemnity insurance - Susi will ask around (could ask Brent?)
- Change polygon to get in rendering the subset map. 
- SFTP test folder has the test files for CTD ingestion. 
- Look at the existing CTD data: 
  - Susi will find out with CTD data to look at. 
  - Pretty sure it is since FTP server is no longer working. 
  - Change FTP to SFTP in ingestion scripts. 
- Running out of time.

TODO:
- [ ] Get Polygon working.
- [ ] Ask Glenn - "specific" questions. 
- [x] Cron jobs process working by end of June.

## 2021-05-14 - Teams Meeting

**Time:** 12:00 - 12:30, 
**Location:** Microsoft Teams
Attendees: Andrea, Susi and Jesse

Notes:
- No meeting next week - Susi is too busy. 
- Schedule meeting for Wednesday 26th, 10:15 am.
- 2 weeks no meeting, then Wednesday after.
- Mud, Gravel, CO2 and Sand should be similar to Benthic. 
- Not clear why the cronjob isn't working on the FTP server. 
- Maybe corn is working, but FTP is not allowed to look, because of permissions and security settings. 
- FTP has files that would be deleted after they have been ingested. 
- Coming into work physically will speed the process up. 
- Perhaps, better to work on the SFTP since this is the production version. 
- Could be a rule for the FTP to go through the firewall.
- Use logging to debug the existing FTP bash script. e.g., Echo to a log file. 
- IT works by physically bothering people, remote work can be unproductive for efficient collaboration.

## 2021-05-28 - Work \w Andrea
**Time:** 12:00 - 12:30, 
**Location:** Niwa
Attendees: Andrea, Jesse 

Notes:
- `$# -eq 0` checks if there are no parameters passed to the script.
- If none, then the usage for the script is displayed to the user. 
- `&&` implies the RHS is evaluated only if the LHS is true. 
- `||` implies the RHS is evaluated only if the LHS is false (opposite). 
- Can connect to the SFTP using Pagegent and WinSCP together. 
- WinSCP provides a visualisation of the directory structure. 
- FTP directory for incoming files is `incoming/AODN/Mooring_Data`.
- Need sudo access to edit the crontab for the root user.
- Byron is taking over the Catalyst roles for Niwa, he can help us with problems.
- "etc/cron.d" - is not bound to any user - so it does not belong to any user. 
- "cron.d" is for system scripts, that may not necessarily belong to a given user. 
- Move the corn job from the "cron.d" to the _robot_ user (Sylvan has done this). 
- Plan to work remotely with Andrea on the NZODN - Monday 3 pm till late. 
- Work in person at Niwa on Wednesday afternoon. 
- Financial year ends at the end of March. 

TODO:
- [x] Fix the polygon for the biology dataset. 
- [x] Get the CTD data ingested using SFTP. 
- [x] Convert ingestion to SFTP for existing data streams.

## 2021-05-31 - Work \w Andrea
**Time:** 12:00 - 12:30, 
**Location:** Microsoft Teams
Attendees: Andrea, Jesse 

Notes:
- `getdata()` function is throwing an error.
- `-a` is deprecated, in a single square bracket it functions as an and binary operator. In double brackets, it checks if a file exists.
- `touch` creates a file, `chmod 700` makes a file executable to the user. 7 responds to read, write and execute.
- `rwx------ robot robot` this is the permissions for the file given by the `ls -la` command. 
- chown - changes the ownership of a file or directory.
- The `fileglob` tells the script what kind of data it needs, i.e. `*\.DAT3`.
- Replicated the existing database for testing the `loadAllMooringScript.sh`.
- Don't want to push changes from our testing to the production environment. 
- Script stores the FTP files in a temporary directory.
- `basename` is a utility that removes the path from a file path. 
- We worked out why the FTP server was no longer working. 
- The script can't handle nested folders for an ftp `mget`.
- It expects the same parent directory structure to be present where it copies the data to.

TODO:
- [x] Email Susi to see what needs to be ingested? 
- [x] Organise in person meeting next week.


## 2021-06-12 - Meeting
**Time:** 10:15 - 11:00, 
**Location:** Microsoft Teams
Attendees: Andrea, Jesse , Susi

Notes:

- We have found that the fisheries data scripts. 
- Should be quite simple to pass as sftp rather than ftp. 
- DAT3 files that we loaded were examples - they need to be removed from production. 
- We do not have a test database or development server. 
- Process: get data via ftp, store in a temporary file, add to database, check if on NZODN.
- Important to focus on one thing at a time. 
- Needs to be done by June - July, before the end of the 2021 financial year.
- Meet with Andrea on 2pm on Tuesday.
- Wellimos cannot `wget` nzodn.nz.
- There is a reverse proxy that redirects this URL in the `/etc/hosts`.
- Sylvian has commented this out for now.
- Now the `wget` command works in the scripts. 
- Just need an `.ssh` key for the robot user, so we can sftp from wellimos.

## 2021-06-17 - Work
**Time:** 12:00 - 18:00, 
**Location:** Remote
Attendees: Jesse

Notes:

- backup mooring folder, test in production.
- `fisheries` already has ingestion process. 

## 2021-06-18 - Work with Andrea
**Time:** 10:15 - 11:00, 
**Location:** Microsoft Teams
Attendees: Andrea, Jesse 

Notes:

- Work with Andrea onwards. 
- Need to remove everything from testing on the production database.
- `wellimos` is not able to connect to the internet outside of Niwa intranet (i.e. `ping google.com`)
- IP address is within the DMZ. 
- There is a local record in the `etc/hosts` that redirects with a reverse proxy. Once removed, the `wget` command works. 
- SFTP works on Andrea's machine, all we need is an SSH key for `wellimos`.

## 2021-06-22 - Meeting
**Time:** 12:00 - 18:00, 
**Location:** Microsoft Teams
Attendees: Andrea, Jesse 

Notes:

- Fisheries datasteam working on SFTP. 
- Moorings datasteam working on SFTP. 
- [ ] TODO oceanographic
- NZODN web portal down! 
  - Failed to reaad XML script somewhere (same bug as before)
- Not likely due to our work in the ingestion. 
- Finish project by end of financial year, June 30th. 
- Copy schema, scopy scripts, metadata record, wms, etc... 

## 2021-06-28- Meeting
**Time:** 10:15 - 11:00, 
**Location:** Microsoft Teams
Attendees: Andrea, Jesse , Susi

Notes:

- Copied schema from NZODN CTD - renamed a new schema called `oceanographic`
- Copied the mooring scripts into a new folder called oceanographic. 
- Renamed scripts in the bin folder. 
- Works up until the verification part of the script.
  - "The varaible __ is missing from the variable definition file: path/to/file"
- Measurements are stored as an hstore, a dictionary of key value pairs. 
- Perhaps, do not have to be hardcoded into the schema, just he `MooringACIIDef.txt` file. 
- Null value in the column `collection_id`, violates not null key constraint. 
- May need values/tuples from the `datasource_type`, not just the schema. 
- Tables used: collection, instrument, location, datasource_type. 
- Works now, with the copied tables, it needed the collection table, in order to insert the values correctly.
- `insert (4, 'oceanographic','Niwa oceanographic CTD dataset')`

- It works, changed the script from Glen, it creates a materialized view and applied this to the oceanographic dataset. 
- robot user needs access to the Postgres database, or instead let it log in as an appropriate user that can create the views. 
- Added the create materialized views method to the end of the `oceanographic/loadOceanographicData.sh` script. 
- Change script to only update the materialized views after full ingestion, not just after each file (wasteful to do this previous way)\
- `[DAT|dat]*` is important to allow ingestion for any type of data file. 

## 2021-07-30 - Meeting
**Time:** 10:15 - 11:00, 
**Location:** Microsoft Teams
Attendees: Andrea, Jesse , Susi

Notes:

- It had a problem with HTTP/HTTPS redirect through the reverse proxy. 
- IPENZ contract for next data ingestion. 
- Aim to publish oceanographic dataset by new week - on NZODN. 
- Dave Bowden - has another dataset in the same format as previous Benthic. 
- Try to parameterize and document the script. 
- Change zip file to "Benthic Biological Dataset Chatham" - better naming conventions.

## 2021-11-02 - Meeting
**Time:** 10:15 - 11:00, 
**Location:** Microsoft Teams
Attendees: Andrea, Jesse , Susi, Kevin

Notes:

- Two datasets: (1) Biological, (2) Chemical analysis
- Give Susi the map name, and she can add it to the metadata on Geonetwork. 
- (1) done by this Friday. 
- Chemical Analysis:
  - more complicated, each station is a point.
  - should return its own seperate data file.
  - processing needed - done by scripting.
- Thursday 12-3pm 4th November - show Andrea the NZODN process. 
- Meeting at some point (same day^) between 12pm - 2pm.

## 2021-11-15 - Christmas Wrap up

**Time:** 12:00 - 12:30, 
**Location:** Niwa
Attendees: Andrea, Glen, Susi and Jesse

Notes:

- 2nd Biological Dataset - Benthic Biological Dataset for Campbell Rise and Chattam Sound - is done. 
- Sned Suzi an email with URLs / explanation for: 
  - oceanographic dataset. 
  - chemical dataset. 
- Chemical dataset, publish next year, can only publish when the research paper is ready. 
- Documentation needed for the ingestion process [Tool](https://readthedocs.org/)
- Possibility of casual work for Niwa involving geographical stuff. 
- Nivos is used by DOC and Niwa. Nissos has changed to Nivos. 
- Full-time data entry job available. 
- WMS seems to be working internally, not externally (i.e. Apache2 https server)

## 2022-02-02 - New Year Meeting

**Time:** 12:00 - 12:30, 
**Location:** Niwa
Attendees: Andrea, Susi, Jesse

Notes:

- Susi's office is in the Allen building. 
- Sign in at reception, due to covid precautions. 
- Fish, Andrea had fish thrown at him. 
- IPENZ contract for 2x datasets + Documentation. 
    1. Ocean acidification dataset  - Kim Curry 
        - needs to be a consistent format. 
        - highest priority - needs a data stream. 
        - ensure consistency for coming years. 
    2. Cath data (trawls) - possible? 
    3. Lyttleton monitoring location dataset - approved by Kevin McKay. 
- Data compliant with standard format for CTD dataset (i.e. CTD, oceanographic, benthic). 
- In 2 years, we will struggle to understand the schemas we made today. It is important to make maintenance easy. 
- Contract may take a while to process, everyone is on leave or on a voyage.

TODO: 
- [x] Readthedocs, provides online documentation that autogenerates a pdf each time the source is updated. 
    - Docs are required to ensure easy maintenance (in case I leave and/or for future me). 
- [ ] TODO: explore existing acidification dataset on NZODN. 

## 2022-04-08 - Andrea's Last Day

**Time:** 13:00 - 14:00, 
**Location:** Microsoft Teams
Attendees: Andrea, Susi, Jesse

Notes:
- Andrea has resigned - taken a new job for his own personal development at snapper. 
- Information for the datasets that Glenn ingested can go on the datasets page of the wiki page - https://psychic-invention.readthedocs.io/en/latest/datasets.html. 
- Audience for documentation is a developer, it can be a very technical description of details related to the ingestion process. 
- Susi will send Lyttleton dataset header file with information regarding the 3rd dataset. 

TODO: 
- [x] continue work on the documentation - write a hello world example for the zip folder. 

## 2022-04-22 - Easter Weekend

**Time:** 13:00 - 14:00, 
**Location:** Microsoft Teams
Attendees: Susi, Jesse

Notes:
- Keep Niwa account for easy internal access. 
- Can easily change the name of a metadata record on GeoNetowk without affecting anything else - this is the last step in the chain before NZODN. 
- Susi will publish the Phosphoric dataset (shortly). 
- Oceanographic (to be published) 
- Benthic II (published) 
- Lyttleton dataset is 80+ XLS spreadsheets. 
  - Each year has several spreadsheets. 
  - Just needs to be published? (yes) 
  - one-off? Susi will ask (yes)

- Next meeting is on Friday 6rh of May - 2 weeks away.

TODO: 
- [x] Need to log in to the Niwa internal GitHub space. 
- [x] See if the Benthic dataset has a timestamp associated with it in the PSQL database. 
- [ ] Ask Glenn how to add the time filter and date metadata to NZODN. 
- [ ] Invoice Susi next week, before or on the 30th of April - as per contract. 

## TODO - Missing meetings 

## 2022-07-15 - Meeting 
**Time:** 13:00 - 14:00, 
**Location:** Microsoft Teams
Attendees: Susi, Jesse

Notes: 
- IPENZ contract has been signed, won't be another one for a while, since the contract was for a longer time period. 
- No word from Kevin on the progress from Byron, but once the server is updated, I just check if the ingestion systems are working. contact
- Susi is on leave for a while, not easily reachable during this time, contact if urgent. 
- Susi asked Kevin about the parameter settings. i.e. "biological", for the Phosphorite dataset. These can be searched for on the NZODN portal, but don't show up in the right category. 
- I can work on documentation, and transfer the docs to the Niwa GitHub, to get some hours in.
- Next meeting: Friday, 2nd of September. 

## 2022-09-09 - Meeting 
**Time:** Friday, 14:00 - 15:00, 
**Location:** Microsoft Teams
Attendees: Susi, Jesse

Notes: 
- Susi is back from leave. 
- Kevin published 3 datasets while Susi was away. 
- Pause all active development on the Wellimos server while Byron is updating it. 
- Pause on writing new documentation, and avoid duplication of work, as may not be up-to-date after the changes. 
- A Digital Object Identifier (DOI) is for the registration and use of persistent interoperable identifiers. 
- When publishing data, academic journals like to use DOIs for citing links o external resources. 
- NZODN does not currently provide this service, GeoNetwork has [functionality](https://geonetwork-opensource.org/manuals/3.10.x/en/user-guide/associating-resources/doi.html) for DOIs, Niwa can not give out DOIs without more work. 
- Next meeting; Friday 23rd of September, 14:00 - 15:00. 

## 2022-10-07 - Meeting 
**Time:** 14:00 - 14:30, 
**Location:** Microsoft Teams
Attendees: Susi, Jesse

Notes: 
- I sent Susi a link to the documentation page on readthedocs https://psychic-invention.readthedocs.io/en/latest
- Hope that updating the system doesn't break any of the existing datasets that have been uploaded - avoid duplication of work. 
- Wait for Byron's progress update from Kevin, before continuing work.
- Next meeting: cancel next meeting, then Susi is at sea for 3 weeks, so **2022-09-18** is the next meeting.
