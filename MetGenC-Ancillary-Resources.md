This document contains a variety of references such as links important webpages and reference documents; AWS long-term access key,  for to communicate to AWS, and tips for troubleshooting MetGenC ingest errors.

# Table of contents
- [1. Links to webpages and documentation](#1-links-to-webpages-and-documentation)
- [2. Raising MetGenC questions or issues](#2-raising-metgenc-questions-or-issues)
- [3. MetGenC log location and checking logs archive status](#3-metgenc-log-location-and-checking-logs-archive-status)
- [4. Kion](#4-kion)
- [5. Direct Ingest Collection and Rule Configuration](#5-direct-ingest-collection-and-rule-configuration) 
  - [5.1 Cumulus Collection and Rule Configuration Template](#51-cumulus-collection-and-rule-configuration-template)

# 1. Links to webpages and documentation
GitHub (main): https://github.com/nsidc/granule-metgen 

GitHub (issue-filing): https://github.com/nsidc/granule-metgen/issues 

GitHub (config file): [granule-metgen/fixtures at main · nsidc/granule-metgen](https://github.com/nsidc/granule-metgen/tree/main/fixtures) 

Sample data staging location for testing with MetGenC: https://staging-http.apps.int.nsidc.org/staging/SAMPLE_DATA/DUCk_project 

Recordings of MetGenC training sessions (Ely & Suzanne, Alan): https://staging-http.apps.int.nsidc.org/staging/crumlyd/metgenC_training

AWS CLI [training](https://www.linkedin.com/learning-login/share?account=42275329&forceAccount=false&redirect=https%3A%2F%2Fwww.linkedin.com%2Flearning%2Faws-for-developers-cli-tips%3Ftrk%3Dshare_ent_url%26shareId%3D%252BznDWJmGSMSYZ3cUugAVZw%253D%253D) which could be helpful / relevant if you choose [Option 2: Use the AWS CLI to Create Configuration Files](https://github.com/nsidc/granule-metgen/blob/main/README.md#option-2-use-the-aws-cli-to-create-configuration-files)

Kion (gateway to the assorted AWS dashboards): https://cloud.earthdata.nasa.gov/
For troubleshooting, I recommend going to (USWest2/Oregon) Step Functions -> State Machines -> [nsidc-cumulus-uat-Ingest_UMMG](https://us-west-2.console.aws.amazon.com/states/home?region=us-west-2#/statemachines/view/arn:aws:states:us-west-2:941673577314:stateMachine:nsidc-cumulus-uat-Ingest_UMMG) 

CMR Mediator: http://cmr-mediator-ui.apps.int.nsidc.org/providers/NSIDC_CUAT or http://cmr-mediator-ui.apps.int.nsidc.org/providers/NSIDC_CPRD

GCMD Keyword Viewer, MimeTypes: https://gcmd.earthdata.nasa.gov/KeywordViewer/scheme/all/ec1a1350-be24-42e6-a5cc-ccb806793def?gtm_keyword=Mime%20Type&gtm_scheme=MimeType

UMM-G Granule-Level Metadata Content and Structure Guidelines for Cumulus Ingest v1.2 (Operational): https://nsidc.atlassian.net/wiki/x/awBLFw

Cloud Notification Mechanism (CNM) Messages Content and Structure Guidelines for Cumulus Ingest v1.2 (Operational): https://nsidc.atlassian.net/wiki/x/RwBLFw

Determining Granule Spatial Representation for Data Producer-Submitted (Metgenned) Data Sets: https://nsidc.atlassian.net/wiki/x/JIwKAw

File Name Guidelines for NSIDC Data Sets: https://nsidc.atlassian.net/wiki/x/K7oKAw

# 2. Raising MetGenC questions or issues
If you encounter problems related to MetGenC's use and/or functionality, please file an issue in the [GitHub](https://github.com/nsidc/granule-metgen/issues) repository. If you have questions, you're welcome to run those by Fitz.
![OPS Testing MetGenC (1)](https://github.com/user-attachments/assets/286a7f83-f128-47f2-ad14-82580b79be56)

# 3. MetGenC log location and checking logs archive status
MetGenC writes an individual log for each processing run. The log file generated is written by default to /share/logs/metgenc and therein will be named based upon the .ini file run with processing: `metgenc-{config-name}-{timestamp}.log`. 
 - The log write directory can be changed as long as it's pointed to an existing, writable directory as the operator chooses by editing log_dir = in the .ini file
 - Logs in /share/logs/metgenc are set to archive daily. This can be checked by running `systemctl list-timers | grep logrotate` from the vm's \~metgenc directory, or at /share/logs/metgenc, to see when the last logrotate.service was run. 

# 4. Kion
Kion is your gateway to the AWS Console. To access the AWS dashboards, login to Kion. Navigate to `nsidc-app-cumulus-uat-7314 -> Cloud Access Roles` in the dropdown and choose NGAPShApplicationDeveloper, then , Web Access. This should take you to the AWS Dashboard. First thing: make sure to set it to us Oregon us-west-2, a.k.a. United States (Oregon). From here, you can launch the following:

* S3 - useful in that if data are shown here by UUID only (not time…for some unhelpful reason), you’ve just verifed that the data made it to the staging bucket ->Buckets->nsidc-cumulus-uat-ingest-staging->external->NSIDC-0081DUCk

* Kinesis - useful for checking that metgenc handed off data to AWS. Go to Data streams->nsidc-cumulus-uat-external_notification/Monitoring. The Incoming Data and PutRecord graphs, when you place your cursor within the actual graphs, should reflect signs of activity happening with your granules. 
    * If the graphs indicate that your files made it here, but you don’t see them in the Cumulus Dashboard, this likely indicates something is amiss with the collection configuration or rule.
    * Check the config and rule content against a collection known to be ingesting correctly. The ARN values (arn & logEventArn) using the same kinesis streams should be identical. If they aren’t that’s your problem. If they are identical, check for other problems (easiest to copy content and run a diff between that and a known-ingesting collection’s. 

* Step Functions - useful for looking at ingest failure details (easier to read here than from within the cumulus dashboard) as to what may be wrong with a collection’s rule or config details if ingest appears to barf. Open the Step Functions dashboard and navigate to: 
    * Step Functions/State machines/State machine: [nsidc-cumulus-uat-Ingest_UMMG](https://us-west-2.console.aws.amazon.com/states/home?region=us-west-2#/statemachines/view/arn:aws:states:us-west-2:941673577314:stateMachine:nsidc-cumulus-uat-Ingest_UMMG)
    * Look at the Executions list—if the granules you’ve tested ingesting are listed, click on one.
    * In the page that opens, click on the down triangle next to Cause to see if anything informative is noted, and also look at the execution in Graph View to see what step failed.

# 5. Direct Ingest Collection and Rule Configuration
Configuring collections for direct ingest to CUAT/CPRD differs reasonably from doing this for collections moving from ECS to Cumulus. The primary difference is that there's not necessarily going to be an existing collection/collection configuration/rule for your collection. Thus, you'll be responsible for adding collections that don't exist. If the collection you need to ingest does exist, its collection and rule configurations will need to be edited see [4.1 Cumulus Collection and Rule Configuration Template](#41-cumulus-collection-and-rule-configuration-template) or just scroll down a wee bit.

a. ~~The CMR Mediator is your friend:~~ I believe this is now irrelevant as it's to be taken on by the Tech Writers!!  
  * ~~CMR Concept, and Title (although this and the Dataset name should match what's on the Pub team Trello card) can be found here.~~
  * ~~This is the utility in which you, the operator, will validate and publish a new collection or an existing collection when changes have been made by a tech writer.~~
  * ~~Once a new data set has been published / and existing data set republished, its CMR State changes from `Create` to `OK`.~~

b. The Cumulus Dashboard is merely you frenemy...at best:
  * At the moment, it's necessary to use the dashboard to configure collections and their rules, however I spend as little time using it as possible since it's log-out happy. Thus, I configure collections and rules by setting them up first in a text file, then copy-pasting the content to the new collection/rule in the Dashboard as I create them. Here's a template (which, for now still assumes everything will be _DUCk something...so when we take this live, I'll take _DUCk references out!!

## 5.1 Cumulus Collection and Rule Configuration Template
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
  "url_path": "XXXX/XXXX/X/{dateFormat(cmrMetadata.TemporalExtent.RangeDateTime.BeginningDateTime, YYYY/MM/DD)}/", | OR  "url_path": "XXXX/XXXX/X/{dateFormat(cmrMetadata.TemporalExtent.SingleDateTime, YYYY/MM/DD)}/",
  "duplicateHandling": "replace",
  "granuleId": "^XXXX_.*\\_DUCk.EEE$",
  "granuleIdExtraction": "^(XXXX_.*\\_DUCk.EEE)$",
  "reportToEms": true,
  "sampleFileName": "XXXX_EASE2_G1km_SMAP_SM_DS_20240615_DUCk.EEE",
  "files": [
    {
      "type": "SCIENCE",
      "regex": "XXXX_.*\\_DUCk.EEE$",
      "bucket": "protected",
      "reportToEms": true,
      "sampleFileName": "XXXX_DUCk.EEE"
    },
    {
      "type": "BROWSE",
      "regex": "\\.BBBB.EEE$",
      "bucket": "public",
      "reportToEms": true,
      "sampleFileName": "XXXX_DUCk.BBBB.EEE"
    },
    {
      "type": "METADATA",
      "regex": "\\.EEE\\.json$",
      "bucket": "public",
      "reportToEms": true,
      "sampleFileName": "XXXX_DUCk.EEE.json"
    },
    {
      "type": "METADATA",
      "regex": "\\.cmr\\.json$",
      "bucket": "private",
      "reportToEms": true,
      "sampleFileName": "XXXX_.EEE.cmr.json"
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
    "collectionConceptID": "CCCCCCCCCCC-NSIDC_CUAT or _CPRD",
    "granuleRecoveryWorkflow": "OrcaRecoveryAdapterWorkflow"
  }
}

+++++++++++++++++=============================+++++++++++++++
Rule config where:
XXXX = collection short name (a.k.a. authID)
V = version number (for data producer-delivered data sets, this will be a single-digit "1", "2", etc.)
RRR = ThrottledQueueRate setting: 5, 200, 500, 750
______________________________________________________________________________________________________

{
	"name": "XXXX_DUCk_V",
	"workflow": "CNM",
	"provider": "Direct_to_Cumulus_S3",
	"collection": {
		"name": "XXXX_DUCk",
		"version": "V"
	},
	"meta": {
		"responseName": "nsidc-cumulus-nnn-external_response",
		"executionNamePrefix": "XXXX_DUCk_V"
	},
	"queueUrl": "<your desired nsidc-cumulus-nnn-ThrottledQueueRateRRR rate url>",
	"rule": {
		"type": "kinesis",
		"arn": "<some arn>",
		"logEventArn": "<some logEventArn>",
		"value": "<some value...>/nsidc-cumulus-nnn-external_notification"
	},
	"state": "ENABLED",
	"updatedAt": 1754437452137,
	"executionNamePrefix": "XXXX_DUCk_1"
}
```


