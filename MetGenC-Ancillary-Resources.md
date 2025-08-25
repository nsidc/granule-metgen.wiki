This document contains a variety of references such as links important webpages and reference documents; AWS long-term access key (LTAKs)setup,  for to communicate to AWS, and tips for troubleshooting MetGenC ingest errors.

# Table of contents
- [1. Links to webpages and documentation](#1-links-to-webpages-and-documentation)
- [2. Generate AWS long-term access key (LTAK)](#2-generate-aws-long-term-access-key)
    * [2.1 To create an LTAK](#21-to-create-an-ltak)
- [3. Raising MetGenC questions or issues](#3-raising-metgenc-questions-or-issues)
- [4. Kion](#4-kion)
- [5. CUAT Direct Ingest Collection and Rule Configuration](#5-cuat-direct-ingest-collection-and-rule-configuration) 
  - [Cumulus Collection and Rule Configuration Template](#cumulus-collection-and-rule-configuration-template)

# 1. Links to webpages and documentation
GitHub (main): https://github.com/nsidc/granule-metgen 

GitHub (issue-filing): https://github.com/nsidc/granule-metgen/issues 

GitHub (config file): [granule-metgen/fixtures at main · nsidc/granule-metgen](https://github.com/nsidc/granule-metgen/tree/main/fixtures) 

Sample data staging location for testing with MetGenC: https://staging-http.apps.int.nsidc.org/staging/SAMPLE_DATA/DUCk_project 

Recordings of MetGenC training sessions (Ely & Suzanne, Alan): https://staging-http.apps.int.nsidc.org/staging/crumlyd/metgenC_training

AWS CLI [training](https://www.linkedin.com/learning-login/share?account=42275329&forceAccount=false&redirect=https%3A%2F%2Fwww.linkedin.com%2Flearning%2Faws-for-developers-cli-tips%3Ftrk%3Dshare_ent_url%26shareId%3D%252BznDWJmGSMSYZ3cUugAVZw%253D%253D) which could be helpful / relevant if you choose [Option 2: Use the AWS CLI to Create Configuration Files](https://github.com/nsidc/granule-metgen/blob/main/README.md#option-2-use-the-aws-cli-to-create-configuration-files)

Kion (gateway to the assorted AWS dashboards): https://cloud.earthdata.nasa.gov/
For troubleshooting, I recommend going to (USWest2/Oregon) Step Functions -> State Machines -> [nsidc-cumulus-uat-Ingest_UMMG](https://us-west-2.console.aws.amazon.com/states/home?region=us-west-2#/statemachines/view/arn:aws:states:us-west-2:941673577314:stateMachine:nsidc-cumulus-uat-Ingest_UMMG) 

CMR Mediator: http://cmr-mediator-ui.apps.int.nsidc.org/providers/NSIDC_CUAT

GCMD Keyword Viewer, MimeTypes: https://gcmd.earthdata.nasa.gov/KeywordViewer/scheme/all/ec1a1350-be24-42e6-a5cc-ccb806793def?gtm_keyword=Mime%20Type&gtm_scheme=MimeType

UMM-G Granule-Level Metadata Content and Structure Guidelines for Cumulus Ingest v1.2 (Operational): https://nsidc.atlassian.net/wiki/x/awBLFw

Cloud Notification Mechanism (CNM) Messages Content and Structure Guidelines for Cumulus Ingest v1.2 (Operational): https://nsidc.atlassian.net/wiki/x/RwBLFw

Determining Granule Spatial Representation for Data Producer-Submitted (Metgenned) Data Sets: https://nsidc.atlassian.net/wiki/x/JIwKAw

File Name Guidelines for NSIDC Data Sets: https://nsidc.atlassian.net/wiki/x/K7oKAw

# 2. Generate AWS long-term access key
Running the `metgenc process` command transmits cnm-s messages to AWS to kick off ingest of data and metadata to Cumulus UAT (CUAT), i.e. end-to-end ingest. Before doing this, you'll need to make sure you’ve set up and sourced an AWS long-term access key (LTAK) in your active virtual environment. At the moment, CUAT is the only relevant environment you need to set up.

You’ll likely need to create an LTAK even if you already have one generated for CUAT, as you’ll have to paste your Secret Access Key into your .aws/credentials file*, and unless you have it saved somewhere handy, your only chance to copy it is at the time it’s generated in Kion. 

*Hint*: If you use KeePass/or another password manager, you can add your CUAT LTAK to it and set an expiration date. LTAKs expire every 60 days, so the expiration date acts as a handy reminder you need to create a new LTAK.

## 2.1 To create an LTAK
a. Make sure you’re on the NSIDC VPN

b. Sign onto [Kion](https://cloud.earthdata.nasa.gov/) and go to the nsidc-app-cumulus-uat-7314 Project page. *Hint*: If nsidc-app-cumulus-uat-7314 isn’t in your Favorites, you can use the search bar to quickly find this Project link. Once there, click the star icon once in the Project to save it to your Favorites for quick access in the future.

c. Click the Cloud Management tab.

d. Click the AWS Long-Term Access Keys sub-tab.

Here, regardless of whether you see `No Long-Term Access Keys` reported or if you see the Key ID associated to your account, you’ll still need to create a new key since that’s the only time you’re able to copy the Secret Access Key content to paste it into your credentials file.

e. On the right of the AWS Long-Term Access Keys pane, click the stacked dots (⋮) and click `Create AWS long-term access keys` 

f. Click the account listed under the first dropdown `nsidc-app-cumulus-uat-7314 (941673577314)`, and under the second dropdown, choose `NGAPShApplicationDeveloper`, then complete the process by clicking the `Generate API Key` button.

g. The Success! popup provides you with your only opportunity to copy your Secret Access Key. Hover over the secret key, choose to copy it and paste it into your credentials file, replacing TBD at aws_secret_access_key, then copy/paste the API Key ID, replacing TBD at the aws_access_key_id. Now's your time to also paste these into KeePass (or equivalent) if you choose and set an expiration period for three months.

**NOTE**: once the “Success!” popup is closed, so is your window of opportunity to copy the Secret Access Key. If anything went sideways between the popup and your credentials file, and you didn’t immortalize it in a password manager like KeePass, you’ll have to create another LTAK to give yourself another chance to copy it.

With the credentials file now populated with your public and secret key values, head back [here](https://github.com/nsidc/granule-metgen/blob/main/README.md#cmr-authentication-and-use-of-collection-metadata) and carry on! 

# 3. Raising MetGenC questions or issues
If you encounter problems related to MetGenC's use and/or functionality, please file an issue in the [GitHub](https://github.com/nsidc/granule-metgen/issues) repository. If you have questions, you're welcome to run those by Fitz.
![OPS Testing MetGenC (1)](https://github.com/user-attachments/assets/286a7f83-f128-47f2-ad14-82580b79be56)

# 4. Kion
Kion is your gateway to the AWS Console. To access the AWS dashboards, login to Kion. Navigate to `nsidc-app-cumulus-uat-7314 -> Cloud Access Roles` in the dropdown and choose NGAPShApplicationDeveloper, then , Web Access. This should take you to the AWS Dashboard. First thing: make sure to set it to us Oregon us-west-2, a.k.a. United States (Oregon). From here, you can launch the following:

* S3 - useful in that if data are shown here by UUID only (not time…for some unhelpful reason), you’ve just verifed that the data made it to the staging bucket ->Buckets->nsidc-cumulus-uat-ingest-staging->external->NSIDC-0081DUCk

* Kinesis - useful for checking that metgenc handed off data to AWS. Go to Data streams->nsidc-cumulus-uat-external_notification/Monitoring. The Incoming Data and PutRecord graphs, when you place your cursor within the actual graphs, should reflect signs of activity happening with your granules. 
    * If the graphs indicate that your files made it here, but you don’t see them in the Cumulus Dashboard, this likely indicates something is amiss with the collection configuration or rule.
    * Check the config and rule content against a collection known to be ingesting correctly. The ARN values (arn & logEventArn) using the same kinesis streams should be identical. If they aren’t that’s your problem. If they are identical, check for other problems (easiest to copy content and run a diff between that and a known-ingesting collection’s. 

* Step Functions - useful for looking at CUAT ingest failure details (easier to read here than from within the cumulus dashboard) as to what may be wrong with a collection’s rule or config details if ingest appears to barf. Open the Step Functions dashboard and navigate to: 
    * Step Functions/State machines/State machine: [nsidc-cumulus-uat-Ingest_UMMG](https://us-west-2.console.aws.amazon.com/states/home?region=us-west-2#/statemachines/view/arn:aws:states:us-west-2:941673577314:stateMachine:nsidc-cumulus-uat-Ingest_UMMG)
    * Look at the Executions list—if the granules you’ve tested ingesting are listed, click on one.
    * In the page that opens, click on the down triangle next to Cause to see if anything informative is noted, and also look at the execution in Graph View to see what step failed.

# 5. CUAT Direct Ingest Collection and Rule Configuration
Configuring collections for direct ingest to CUAT differs reasonably from doing this for collections moving from ECS to Cumulus. The primary difference is that there's likely not going to be an existing collection/collection configuration/rule in CUAT. You'll have to add collections that don't exist. And if they do exist, their collection and rule configurations will need significant editing.

a. The CMR Mediator is your friend: 
  * CMR Concept, and Title (although this and the Dataset name should match what's on the Pub team Trello card) can be found here.
  * This is the utility in which you, the operator, will validate and publish a new collection or an existing collection when changes have been made by a tech writer..
    * Once a new data set has been published / and existing data set republished, its CMR State changes from `Create` to `OK`.

b. The Cumulus Dashboard is merely you frenemy...at best:
  * At the moment, it's necessary to use the dashboard to configure collections and their rules, however I spend as little time using it as possible since it's log-out happy. Thus, I configure collections and rules by setting them up first in a text file, then copy-pasting the content to the new collection/rule in the Dashboard as I create them. Here's a template (which, for now still assumes everything will be _DUCk something...so when we take this live, I'll take _DUCk references out!!

## Cumulus Collection and Rule Configuration Template
```
Collection template for config and rule configs where:
XXXX = collection short name (a.k.a. authID)
EEE = data type extension
BBBB = the part of the file name that indicates it's the browse file
MMMM = MimeType (from GCMD)
CCCCCCCCCCC = CMR CONCEPT ID
TTTT = data set title
VVVV = data set version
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
    "collectionConceptID": "CCCCCCCCCCC-NSIDC_CUAT",
    "granuleRecoveryWorkflow": "OrcaRecoveryAdapterWorkflow"
  }
}

+++++++++++++++++=============================+++++++++++++++
Rule config where:
XXXX = collection short name (a.k.a. authID)
V = version number (for data producer-delivered data sets, this will be a single-digit "1", "2", etc.)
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
		"responseName": "nsidc-cumulus-uat-external_response",
		"executionNamePrefix": "XXXX_DUCk_V"
	},
	"queueUrl": "https://sqs.us-west-2.amazonaws.com/941673577314/nsidc-cumulus-uat-ThrottledQueueRate750",
	"rule": {
		"type": "kinesis",
		"arn": "948faf3f-74fc-453c-8abf-0b9e392bccaf",
		"logEventArn": "01ff3a8f-a82c-4ffd-8031-3cfbebeebe6c",
		"value": "arn:aws:kinesis:us-west-2:941673577314:stream/nsidc-cumulus-uat-external_notification"
	},
	"state": "ENABLED",
	"updatedAt": 1754437452137,
	"executionNamePrefix": "XXXX_DUCk_1"
}
```


