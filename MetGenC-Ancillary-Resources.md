This document contains a variety of references such as links important webpages and reference documents; AWS long-term access key,  for to communicate to AWS, and tips for troubleshooting MetGenC ingest errors.

# Table of contents
- [1. Links to webpages and documentation](#1-links-to-webpages-and-documentation)
  - [1.1 MetGenC GitHub](#11-metgenc-github)
  - [1.2 Staging Data locations for MetGenC ingest](#12-staging-data-locations-for-metgenc-ingest)
  - [1.3 Recordings of MetGenC training sessions](#13-recordings-of-metgenc-training-sessions)
  - [1.4 Kion](#14-kion)
  - [1.5 CMR Mediator](#15-cmr-mediator)
  - [1.6 GCMD Keyword Viewer](#16-gcmd-keyword-viewer)
  - [1.7 UMMG Granule Level Metadata Content and Structure Guidelines for Cumulus Ingest](#17-ummg-granule-level-metadata-content-and-structure-guidelines-for-cumulus-ingest)
  - [1.8 Cloud Notification Mechanism (CNM) Messages Content and Structure Guidelines for Cumulus Ingest](#18-cloud-notification-mechanism-cnm-messages-content-and-structure-guidelines-for-cumulus-ingest)
  - [1.9 Determining Granule Spatial Representation for Data Producer Submitted (Metgenned) Data Sets](#19-determining-granule-spatial-representation-for-data-producer-submitted-metgenned-data-sets)
  - [1.10 File Naming Guidelines](#110-file-naming-guidelines)
- [2. Raising MetGenC questions or issues](#2-raising-metgenc-questions-or-issues)
- [3. Writable mounts for MetGenC](#3-writable-mounts-for-metgenc)
  - [3.1 MetGenC log details](#31-metgenc-log-details)
- [4. Recommended directory paths in .ini files](#4-recommended-directory-paths-in-ini-files)
  - [4.1 Remote path content in .ini example](#41-remote-path-content-in-ini-example)
  - [4.2 Recommended .ini file location](#42-recommended-ini-file-location)
- [5. Regex examples](#5-regex-examples)
- [6. Kion](#6-kion)
- [7. Direct Ingest Collection and Rule Configuration](#7-direct-ingest-collection-and-rule-configuration) 
  - [7.1 Throttle queue rates described](#71-throttle-queue-rates-described)
  - [7.2 Cumulus Collection and Rule Configuration Template](#72-cumulus-collection-and-rule-configuration-template)
  - [7.3 Notes and tips for collection configuration and collection or rule templates](#73-notes-and-tips-for-collection-configuration-and-collection-or-rule-templates)
    - [7.3.1 Changes from ECS Bent-Pipe Collection Config to MetGenC](#731-changes-from-ecs-bent-pipe-collection-config-to-metgenc)
    - [7.3.2. Use MetGenC to Reingest Granules instead of resubmitting granules via the Dashboard](#732-use-metgenc-to-reingest-granules-instead-of-resubmitting-granules-via-the-dashboard)
    - [7.3.3. Copy queueUrl from SQS](#733-copy-queueurl-from-sqs)
    - [7.3.4. Copy Rule Value from Kinesis](#734-copy-rule-value-from-kinesis)
    - [7.3.5. Using file command](#735-using-file-command)


# 1. Links to webpages and documentation

## 1.1 Metgenc GitHub 
(main): https://github.com/nsidc/granule-metgen 
(issue-filing): https://github.com/nsidc/granule-metgen/issues 
(config file): [granule-metgen/fixtures at main · nsidc/granule-metgen](https://github.com/nsidc/granule-metgen/tree/main/fixtures) 

## 1.2 Staging Data locations for MetGenC ingest 
 * /disks/sidads_staging/SNOWEX_metgenc
 * /disks/sidads_staging/team1_metgen/
 * /disks/restricted_ftp/ops_data/incoming/HMA (looks like this used to be a metgen staging dir)
 * /disks/restricted_ftp/ops_data/incoming/SMAP (looks like this used to be a metgen staging dir)

## 1.3 Recordings of MetGenC training sessions
(Marin, Ely & Suzanne, Alan, Jessica, and NISE_A2 D2C ingest training): https://staging-http.apps.int.nsidc.org/staging/crumlyd/metgenC_training

## 1.4 Kion
The gateway to the assorted AWS dashboards: https://cloud.earthdata.nasa.gov/

## 1.5 CMR Mediator
http://cmr-mediator-ui.apps.int.nsidc.org/providers/NSIDC_CUAT or http://cmr-mediator-ui.apps.int.nsidc.org/providers/NSIDC_CPRD

## 1.6 GCMD Keyword Viewer
MimeTypes: https://gcmd.earthdata.nasa.gov/KeywordViewer/scheme/all/ec1a1350-be24-42e6-a5cc-ccb806793def?gtm_keyword=Mime%20Type&gtm_scheme=MimeType

## 1.7 UMMG Granule-Level Metadata Content and Structure Guidelines for Cumulus Ingest
https://nsidc.atlassian.net/wiki/x/awBLFw

## 1.8 Cloud Notification Mechanism (CNM) Messages Content and Structure Guidelines for Cumulus Ingest
https://nsidc.atlassian.net/wiki/x/RwBLFw

## 1.9 Determining Granule Spatial Representation for Data Producer Submitted (Metgenned) Data Sets
https://nsidc.atlassian.net/wiki/x/JIwKAw

## 1.10 File Naming Guidelines
https://nsidc.atlassian.net/wiki/x/K7oKAw

# 2. Raising MetGenC questions or issues
If you encounter problems related to MetGenC's use and/or functionality, please file an issue in the [GitHub](https://github.com/nsidc/granule-metgen/issues) repository. If you have questions, you're welcome to run those by Fitz.
![OPS Testing MetGenC (1)](https://github.com/user-attachments/assets/286a7f83-f128-47f2-ad14-82580b79be56)

# 3. Writable mounts for MetGenC
There are two writeable directories mounted to the VM:
 - /share/apps/metgenc is the directory recommended for writing ummg and cnm output files and for storing ini files
 - /share/logs/metgenc is the directory where logs are written by default when metgenc's init command is used to create an .ini file.
   - logs written here are compressed and archived, making it the best log-writing destination. Thus, if you've copied an
   existing .ini file, make sure the [Settings] section contains `log_dir = /share/logs/metgenc`. 
## 3.1 MetGenC log details
MetGenC writes an individual log each time metgenc process is run; by default the log is written to /share/logs/metgenc. Therein, the log will be named based upon the .ini file run with processing + the processing timestamp: `metgenc-{config-name}-{timestamp}.log`. 
 - The path to where logs are written may be changed in the .ini file as long as it's still pointing to an existing, writable directory.
 - Logs in /share/logs/metgenc are set to archive daily. This can be checked by running `systemctl list-timers | grep logrotate` from the vm's \~metgenc directory, or at /share/logs/metgenc, to see when the last logrotate.service was run.

# 4. Recommended directory paths in .ini files
It's _strongly_ recommended that a collection's .ini and output files are stored in /share/apps/metgenc, and that data, premet, spatial files are stored off the vm (see [3. Writable mounts for MetGenC](#3-writable-mounts-for-metgenc) above). Data, premet, spatial, and output paths should reflect these remote storage areas in the collection's .ini file. This keeps the MetGenC vm streamlined so Blue/Green swaps are inconsequential, i.e., no important files would be lost as a result of the swap. 
 - Operator is responsible for creating a collection directory under its mission dir.
   - Within the collection dir, `init` and `output` subdirectories need to be created, and within `output`, `ummg` and `cnm` subdirectories need to be created.
 - Remember to keep these output directories tidy following successful ingest to CPRD, however!!
## 4.1 Remote path content in .ini example
```
[Source]
#all of the following are pointing off-vm to where there's plenty of storage volume to accommodate the staged data, premet, and spatial files.
data_dir = /disks/sidads_staging/SNOWEX_metgen/SNEX23_CSU_GPR_metgen/data
premet_dir = /disks/sidads_staging/SNOWEX_metgen/SNEX23_CSU_GPR_metgen/premet
spatial_dir = /disks/sidads_staging/SNOWEX_metgen/SNEX23_CSU_GPR_metgen/spatial

[Collection]
auth_id = SNEX23_CSU_GPR
version = 1
provider = Direct_to_Cumulus_S3

[Destination]
local_output_dir = /share/apps/metgenc/SNEX23_CSU_GPR/output
ummg_dir = ummg
kinesis_stream_name = nsidc-cumulus-${environment}-external_notification
staging_bucket_name = nsidc-cumulus-${environment}-ingest-staging
write_cnm_file = True
overwrite_ummg = True

[Spatial]
spatial_polygon_enabled = false

[Settings]
checksum_type = SHA256
log_dir = /share/logs/metgenc 
```
## 4.2 Recommended .ini file location
Keeping .ini files in /share/apps/metgenc/init will keep them safe from being wiped out during Blue/Green swaps and here they'll also be backed up.
For example: `metgenc process -d -c /share/apps/metgenc/init/SNEX23_CSU_GPR.ini -e <prod or uat> -n 1`

# 5. Regex examples
These may not be the most well-written regex, but they work (for anyone who knows how to streamline these, comments/suggestions are welcome)! Noting them here in case they're helpful for others when a lot is going on in file names.

`(authID_)(?P<granuleid>[A-Z0-9]+_[A-Z0-9]+_[A-Z0-9]+_\d{8}-\d{8})(_v01\.0)` will capture multi-file granules with the following sort of file names:
```
authID_BC15_TL_WB_20221014-20240117_v01.0.ext
authID_BC7_TL_EB_20221014-20230901_v01.0.ext
authID_CP_BA_2_20221027-20241106_v01.0.ext
authID_CP_DB_15_20221023-20231226_v01.0.ext
authID_CP_EA_4_20221026-20240909_v01.0.ext
authID_CP_MB_14_20221019-20240713_v01.0.ext
authID_CP_SA_5_20221023-20241106_v01.0.ext
```

`(authID_)(?P<granuleid>[A-Z0-9]+_[A-Z0-9]+_[A-Z0-9]+_[A-Z0-9]+_\d{8}-\d{8})(_v01\.0)` will capture multi-file granules with the following sort of file names:
```
authID_SD_BC7_TL_WB_20221014-20240117_v01.0.ext
authID_DTM_BC7_TL_EB_20221014-20240117_v01.0.ext
authID_SD_CP_DB_15_20221027-20241106_v01.0.ext
authID_DTM_CP_DB_15_20221027-20241106_v01.0.ext
authID_SD_CP_EA_4_20221019-20240713_v01.0.ext
authID_DTM_CP_EA_4_20221019-20240713_v01.0.ext
```

`(SNEX21_BR_GPR_)(?P<granuleid>IDBRB(S|T|M)_\d{8}_)(?:(_|map_|\d{1}_map_|\d{1}_))(v01)` uses the "|" (meaning "or") function to match varying names like:
```
SNEX21_BR_GPR_IDBRBS_20210120_1_v01.csv
SNEX21_BR_GPR_IDBRBS_20210120_1_v01.png
SNEX21_BR_GPR_IDBRBS_20210120_1_map_v01.png
SNEX21_BR_GPR_IDBRBM_20210126_1_map_v01.png
SNEX21_BR_GPR_IDBRBM_20210126_1_v01.png
SNEX21_BR_GPR_IDBRBM_20210126_1_v01.csv
SNEX21_BR_GPR_IDBRBT_20210316_map_v01.png
SNEX21_BR_GPR_IDBRBT_20210316__v01.csv
```

<meta http-equiv="Content-Style-Type" content="text/css">
<title></title>
<meta name="Generator" content="Cocoa HTML Writer">
<meta name="CocoaVersion" content="2575.7">
<style type="text/css">
p.p1 {margin: 0.0px 0.0px 0.0px 0.0px; font: 12.0px Helvetica}
</style>
</head>
<body>

SNEX21_BR_GPR_IDBRBS_20210303_2_V01.Csv~
--



</body>
</html>



# 6. Kion
Kion is your gateway to the AWS Console. To access the AWS dashboards, login to Kion. Navigate to `nsidc-app-cumulus-<uat or prod>-7314 -> Cloud Access Roles` in the dropdown and choose NGAPShApplicationDeveloper, then , Web Access. This should take you to the AWS Dashboard. First thing: make sure to set it to us Oregon us-west-2, a.k.a. United States (Oregon). From here, you can launch the following:

* S3 - useful to check that in ->Buckets->nsidc-cumulus-<uat or prod>-ingest-staging->external, the collection you've ingested with metgenc is present, and contains the files the cnm indicates should be here. Organized by UUID; the UUID is printed to screen when you run metgenc process and is written to the metgenc log for that processing run, so you can copy a chunk of it and search here to find a specific set of files.

* Kinesis - useful for checking that metgenc handed off data to AWS. Go to Data streams->nsidc-cumulus-<uat or prod>-external_notification/Monitoring. The Incoming Data and PutRecord graphs, when you place your cursor within the actual graphs, should reflect signs of activity happening with your granules. 
    * If the graphs indicate that your files made it here, but you don’t see them in the Cumulus Dashboard, this likely indicates something is amiss with the collection configuration or rule.
    * Check the config and rule content against a collection known to be ingesting correctly. The ARN values (arn & logEventArn) using the same kinesis streams should be identical. If they aren’t that’s your problem. If they are identical, check for other problems (easiest to copy content and run a diff between that and a known-ingesting collection’s. 

* Step Functions - useful for looking at ingest failure details (easier to read here than from within the cumulus dashboard) as to what may be wrong with a collection’s rule or config details if ingest appears to barf. Open the Step Functions dashboard and navigate to: 
    * Step Functions/State machines/State machine: [nsidc-cumulus-<uat or prod>-Ingest_UMMG]
    * Look at the Executions list—if the granules you’ve tested ingesting are listed, click on one.
    * In the page that opens, click on the down triangle next to Cause to see if anything informative is noted, and also look at the execution in Graph View to see what step failed.

# 7. Direct Ingest Collection and Rule Configuration
Configuring collections for direct ingest  differs from how it was  moving from ECS to Cumulus through the bent pipe. You'll be responsible for creating collections that don't exist to CUAT/CPRD, and if a collection configuration does exist, it and its rule will need to be edited to work with UMMG granule-level metadata files. See [6.2 Cumulus Collection and Rule Configuration Template](#62-cumulus-collection-and-rule-configuration-template) below.

At the moment, I use the CUAT* Cumulus Dashboard to configure collections and rules, however I spend as little time using it as possible since it's a pain. I therefore write up or edit the contents of collection configs and rules in a text file (sticking with using JSON formatting), and then copy-paste from the text file into new collection/rules I've created in Dashboard.

\*For the CPRD Dashboard though:
* Manually creating a new collection using the `+ Add Collection` works fine, however...
* Creating a new rule for an existing or new collection is a no-go. While it _can_ be done, it shouldn't be done because any editing of a rule throws ingest into a tizzy, thus use of the api is required to create rules (and if a rule needs to be updated, that translates into needing to disable/delete the existing rule and creating it anew!).

E.g. 
make token on n8cis01 as cmshared:
```
setenv LAUNCHPAD_PASSWORD `/home/cmshared/OPS_SCRIPTS/token_tools/get_launchpad_token.sh`
```

then export the rule, also from n8cis01 as cmshared:
```
curl -X POST -s -H "Authorization: Bearer $LAUNCHPAD_PASSWORD" "https://api.nsidc.earthdatacloud.nasa.gov/rules/" --header 'Content-Type: application/json' --data @afitzger/SNEX23_TLI_1
```
where:
- a `LAUNCHPAD_PASSWORD` token has been created
- `--data` points to where the json-formatted file containing the rule details.

The rule only needs to contain the following (but with actual queue url and arn values). 
```
{
	"name": "SNEX23_TLI_1",
	"workflow": "CNM",
	"provider": "Direct_to_Cumulus_S3",
	"collection": {
		"name": "SNEX23_TLI",
		"version": "1"
	},
	"meta": {
		"responseName": "nsidc-cumulus-prod-external_response",
		"executionNamePrefix": "SNEX23_TLI_1"
	},
	"queueUrl": "<specific to the nsidc-cumulus-<environment, uat or prod>-ThrottledQueueRateRRR environment and rate>",
	"rule": {
		"type": "kinesis",
		"value": "<arn kinesis stream name>/nsidc-cumulus-<environment, uat or prod>-external_notification"
	},
	"state": "ENABLED",
	"executionNamePrefix": "SNEX23_TLI_1"
}
```


## 7.1 Throttle queue rates described
* 750 granules/sec - default - used for small granules with few files per granule.
* 500 granules/sec - used for med-large sized granules or granules with more than ~10 files/granule (ATL).
* 200 granules/sec - good for larger data (>1GB/granule; ATL03 or similar) or granules with more than 10 files/granule.
* 5 granules/sec - used for very large granules or granules with a lot of files (>75 files/granule; ATL12 or similar).

## 7.2 Cumulus Collection and Rule Configuration Template
Note: for a handy script to work with collection and rule config, see the Creating a New Direct to Cumulus Collection confluence page at https://nsidc.atlassian.net/wiki/spaces/TECHS/pages/832995330/Creating+a+New+Direct+to+Cumulus+Collection#How-to-call-the-script

This template will apply to all collections containing RangeDateTime-type granules. For collections comprising **SingleDateTime**-type granules (e.g. photos, such as OLVIS1A or IODMS1B), the url_path needs to be updated to:
```
"<mission name>/<authID>/<verion id>/{dateFormat(cmrMetadata.TemporalExtent.SingleDateTime, YYYY/MM/DD)}/",
```
 
```
Collection template for config and rule configs where:
XXXX = collection short name (a.k.a. authID)
EEE = data type extension
BBBB = the part of the file name that indicates it's the browse file
MMMM = MimeType (from GCMD)
CCCCCCCCCCC = CMR CONCEPT ID
TTTT = data set title
VVVV = data set version
NNN = environment (uat or prod)
`DUCk` is of course a made up file name, collection name suffix, relevant only for testing for the MetGenC development effort, and will
be edited out of this Wiki page on October 1 (or there abouts when SIPSMetgen is no longer used).
_______________________

{
  "name": "XXXX",
  "version": "1",
  "process": "ummg-metadata",
  "url_path": "<mission name>/XXXX/<verion id>/{dateFormat(cmrMetadata.TemporalExtent.RangeDateTime.BeginningDateTime, YYYY/MM/DD)}/",
  "duplicateHandling": "replace",
  "granuleId": "^XXXX_.*\\.EEE$",
  "granuleIdExtraction": "^(XXXX_.*\\.EEE)$",
  "reportToEms": true,
  "sampleFileName": "XXXX_<file name>.EEE",
  "files": [
    {
      "type": "SCIENCE",
      "regex": "XXXX_.*\\.EEE$",
      "bucket": "protected",
      "reportToEms": true,
      "sampleFileName": "XXXX_<file name>.EEE"
    },
    {
      "type": "BROWSE",
      "regex": "\\_BBBB.EEE$",
      "bucket": "public",
      "reportToEms": true,
      "sampleFileName": "XXXX_<file name>_BBBB.EEE"
    },
    {
      "type": "METADATA",
      "regex": "\\.EEE\\.json$",
      "bucket": "public",
      "reportToEms": true,
      "sampleFileName": "XXXX_<file name>.EEE.json"
    },
    {
      "type": "METADATA",
      "regex": "\\.cmr\\.json$",
      "bucket": "private",
      "reportToEms": true,
      "sampleFileName": "XXXX_<file name>.EEE.cmr.json"
    }
  ],
  "updatedAt": 1754437849346,
  "meta": {
    "checksum": [
      "ALL"
    ],
    "datasetId": "TTTT VVVV",
    "XMLCMRPost": true,
    "extensions": {
      "EEE": [
        "application/MMMM",
        "MMMM"
      ],
      "json": [
        "application/json",
        "JSON"
      ]
    },
    "bucketExcludes": [
      "private",
      "other"
    ],
    "collectionConceptID": "CCCCCCCCCCC-NSIDC_CUAT or _CPRD",
    "granuleRecoveryWorkflow": "OrcaRecoveryAdapterWorkflow"
  }
}

+++++++++++++++++=============================+++++++++++++++
Rule config where:
XXXX = collection short name (a.k.a. authID)
V = version number (for data producer-delivered data sets, this will be a single-digit "1", "2", etc.)
NNN = environment (uat or prod)
RRR = ThrottledQueueRate setting: 5, 200, 500, 750
______________________________________________________________________________________________________

{
	"name": "XXXX_V",
	"workflow": "CNM",
	"provider": "Direct_to_Cumulus_S3",
	"collection": {
		"name": "XXXX",
		"version": "V"
	},
	"meta": {
		"responseName": "nsidc-cumulus-NNN-external_response",
		"executionNamePrefix": "XXXX_V"
	},
	"queueUrl": "<specific to the nsidc-cumulus-NNN-ThrottledQueueRateRRR environment and rate>",
	"rule": {
		"type": "kinesis",
		"value": "<arn kinesis stream name>/nsidc-cumulus-NNN-external_notification"
	},
	"state": "ENABLED",
	"executionNamePrefix": "XXXX_1"
}
```
## 7.3 Notes and tips for collection configuration and collection or rule templates:

### 7.3.1 Changes from ECS Bent-Pipe Collection Config to MetGenC
see https://nsidc.atlassian.net/wiki/spaces/TECHS/pages/1456242695/Changes+needed+to+MetgenC+ingest+existing+Bent+Pipe+collections
### 7.3.2. Use MetGenC to Reingest Granules instead of resubmitting granules via the Dashboard
If you need to make changes to a configuration after trying to ingest granules to CUAT/CPRD but finding errors, granules must be re-ingested via MetGenC (not resubmitted via the dashboard) in order to stand a chance of ingesting successfully.

### 7.3.3. Copy queueUrl from SQS
queueUrl can be copied from the Simple Queue Service page for a given throttle queue rate
<img width="922" height="395" alt="SQS_throttle-q" src="https://github.com/user-attachments/assets/46c45b2c-e7e9-4e84-a6cb-d837ba345a55" />

### 7.3.4. Copy Rule Value from Kinesis
The rule/value can be copied from Kinesis within the nsidc-cumulus-uat-external_notification stream
<img width="1118" height="370" alt="Kinesis_stream" src="https://github.com/user-attachments/assets/1c4df401-5c62-4997-9a38-f4bbfe835e3d" />

### 7.3.5. Using file command
`file <filename>` and `file --mime-type <filename>` are helpful when determining how to assign correct mime-type and file types to the "extensions" section of a collection configuration.

<img width="1171" height="223" alt="type-mime type and extensions in collection config" src="https://github.com/user-attachments/assets/e903c8e9-086a-4191-b34d-b1b695608904" />
