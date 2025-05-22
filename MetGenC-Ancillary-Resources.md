This document contains a variety of references such as links important webpages and reference documents; AWS long-term access key (LTAKs)setup,  for to communicate to AWS, and tips for troubleshooting MetGenC ingest errors.

# Table of contents
- [1. Links to important webpages and documentation](#1-links-to-important-webpages-and-documentation)
- [2. Fleshing out MetGenC directory structure and AWS credentials](#2-fleshing-out-metgenc-directory-structure-and-aws-credentials)
  * [2.1 Create directories for MetGenC input and output files](#21-create-directories-for-metgenc-input-and-output-files)
    * [2.1.1 Example directory structure](#211-example-directory-structure)
  * [2.2 Generate AWS long-term access key (LTAK)](#22-generate-aws-long-term-access-key)
    * [2.2.1 To create an LTAK](#221-create-an-ltak)
- [3. Raising MetGenC questions or issues](#3-raising-metgenc-questions-or-issues)
- [4. I've installed MetGenC, now what?](#4-ive-installed-metgenc-now-what)
- [5. Kion](#5-kion)

# 1. Links to important webpages and documentation
Pypi: https://pypi.org/project/nsidc-metgenc/  

GitHub (main): https://github.com/nsidc/granule-metgen 

GitHub (issue-filing): https://github.com/nsidc/granule-metgen/issues 

GitHub (config file): [granule-metgen/fixtures at main · nsidc/granule-metgen](https://github.com/nsidc/granule-metgen/tree/main/fixtures) 

Sample data staging location for testing with MetGenC: https://staging-http.apps.int.nsidc.org/staging/SAMPLE_DATA/DUCk_project/NSIDC-0081DUCk/ 

AWS CLI [training](https://www.linkedin.com/learning-login/share?account=42275329&forceAccount=false&redirect=https%3A%2F%2Fwww.linkedin.com%2Flearning%2Faws-for-developers-cli-tips%3Ftrk%3Dshare_ent_url%26shareId%3D%252BznDWJmGSMSYZ3cUugAVZw%253D%253D) which could be helpful / relevant if you choose [Option 2: Use the AWS CLI to Create Configuration Files](https://github.com/nsidc/granule-metgen/blob/main/README.md#option-2-use-the-aws-cli-to-create-configuration-files)

Kion (gateway to the assorted AWS dashboards): https://cloud.earthdata.nasa.gov/ 

UMM-G Granule-Level Metadata Content and Structure Guidelines for Cumulus Ingest v1.2 (Operational): https://nsidc.atlassian.net/wiki/x/awBLFw

Cloud Notification Mechanism (CNM) Messages Content and Structure Guidelines for Cumulus Ingest v1.2 (Operational): https://nsidc.atlassian.net/wiki/x/RwBLFw

# 2. Fleshing out MetGenC directory structure and AWS credentials 
There are two MetGenC-related tasks that don't fall within the purview of MetGenC's pypi/GitHub README.md documentation: five directories need to be manually added to your virtual environment (venv); and you'll need to populate the credentials file in your hidden aws directory.

## 2.1 Create directories for MetGenC input and output files

The default directory structure you'll see in your venv following installation of MetGenC
```
drwxr-xr-x  28 afitzger  staff  896 Feb 20 17:25 bin
drwxr-xr-x   3 afitzger  staff   96 Feb 20 17:24 include
drwxr-xr-x   3 afitzger  staff   96 Feb 20 17:24 lib
-rw-r--r--   1 afitzger  staff  295 Feb 20 17:24 pyvenv.cfg
```

You’ll need to add three directories in order to locally store data files for: ingest, configuration file(s), and the json output files MetGenC will create. The examples below show the directories that need to be created:

**/data** --Copy the NSIDC0081-DUCk data files into this /data directory from the [sample data staging location](http://staging-http.apps.int.nsidc.org/staging/SAMPLE_DATA/).

**/init** --To start, you can either copy the test.ini config from [GitHub](https://github.com/nsidc/granule-metgen/tree/issue-103/fixtures) to use as a template and edit to meet your needs, or create one from scratch by running metgenc init -c init/<name of config file to create>.ini*.

**/output** --Once you make this directory, create the following two subdirectories. :

      /cnm
      /ummg

The cnm and ummg directories will be populated by MetGenC when the `metgenc process` command is run, whereas operators will have to move or symlink data to the `data` directory, and store the config file (or many of them for many data sets) in the `init` directory.


### 2.1.1 Example directory structure
The directories I explained above are shown below with ** following their names to highlight that they're the ones needing to be manually added:
```
drwxr-xr-x  27 afitzger  staff    864 Jan  9 16:58 bin
drwxr-xr-x   5 afitzger  staff    160 Jan 21 16:01 data**
drwxr-xr-x   3 afitzger  staff     96 Dec 24 08:32 include
drwxr-xr-x   3 afitzger  staff     96 Dec 24 08:42 init**
drwxr-xr-x   3 afitzger  staff     96 Dec 24 08:32 lib
-rw-r--r--   1 afitzger  staff  12577 Dec 24 08:50 metgenc.log
drwxr-xr-x   5 afitzger  staff    160 Dec 24 08:43 output**
-rw-r--r--   1 afitzger  staff    294 Dec 24 08:32 pyvenv.cfg
The metgenc.log file will be created/added to anytime MetGenC is run.

$ tree data init output
data
└── 0081DUCk
   ├── NSIDC0081_SEAICE_PS_S25km_20211104_v2.0_DUCk.nc
   └── NSIDC0081_SEAICE_PS_S25km_20211105_v2.0_DUCk.nc
└──init (empty until either "metgenc init" is run to generate a configuration file OR the granule-metgen/fixtures/test.ini from GitHub, or a different .ini, is copied/pasted here)
   └── 0081DUCkBRWS.ini 
└──output (ummg will be populated by MetGenC after "metgenc process" is run, with or without the dry run option, and cnm will be created and/or populated when your data set's config file contains `write_cnm_file = True`)
   ├── cnm**
   │   ├── NSIDC0081_SEAICE_PS_S25km_20211104_v2.0_DUCk.nc.cnm.json
   │   └── NSIDC0081_SEAICE_PS_S25km_20211105_v2.0_DUCk.nc.cnm.json
   └── ummg**
       ├── NSIDC0081_SEAICE_PS_S25km_20211104_v2.0_DUCk.nc.json
       └── NSIDC0081_SEAICE_PS_S25km_20211105_v2.0_DUCk.nc.json
```

## 2.2 Generate AWS long-term access key
Running the `metgenc process` command transmits cnm-s messages to AWS to kick off ingest of data and metadata to Cumulus UAT (CUAT), i.e. end-to-end ingest. Before doing this, you'll need to make sure you’ve set up and sourced an AWS long-term access key (LTAK) in your active virtual environment. At the moment, CUAT is the only relevant environment you need to set up.

You’ll likely need to create an LTAK even if you already have one generated for CUAT, as you’ll have to paste your Secret Access Key into your .aws/credentials file*, and unless you have it saved somewhere handy, your only chance to copy it is at the time it’s generated in Kion. 

*Hint*: If you use KeePass/or another password manager, you can add your CUAT LTAK to it and set an expiration date. LTAKs expire every 60 days, so the expiration date acts as a handy reminder you need to create a new LTAK.

### 2.2.1 To create an LTAK
1. Make sure you’re on the NSIDC VPN

2. Sign onto [Kion](https://cloud.earthdata.nasa.gov/) and go to the nsidc-app-cumulus-uat-7314 Project page. *Hint*: If nsidc-app-cumulus-uat-7314 isn’t in your Favorites, you can use the search bar to quickly find this Project link. Once there, click the star icon once in the Project to save it to your Favorites for quick access in the future.

3. Click the Cloud Management tab.

4. Click the AWS Long-Term Access Keys sub-tab.

Here, regardless of whether you see `No Long-Term Access Keys` reported or if you see the Key ID associated to your account, you’ll still need to create a new key since that’s the only time you’re able to copy the Secret Access Key content to paste it into your credentials file.

5. On the right of the AWS Long-Term Access Keys pane, click the stacked dots (⋮) and click `Create AWS long-term access keys` 

6. Click the account listed under the first dropdown `nsidc-app-cumulus-uat-7314 (941673577314)`, and under the second dropdown, choose `NGAPShApplicationDeveloper`, then complete the process by clicking the `Generate API Key` button.

7. The Success! popup provides you with your only opportunity to copy your Secret Access Key. Hover over the secret key, choose to copy it and paste it into your credentials file, replacing TBD at aws_secret_access_key, then copy/paste the API Key ID, replacing TBD at the aws_access_key_id. Now's your time to also paste these into KeePass (or equivalent) if you choose and set an expiration period for three months.

**NOTE**: once the “Success!” popup is closed, so is your window of opportunity to copy the Secret Access Key. If anything went sideways between the popup and your credentials file, and you didn’t immortalize it in a password manager like KeePass, you’ll have to create another LTAK to give yourself another chance to copy it.

With the credentials file now populated with your public and secret key values, head back [here](https://github.com/nsidc/granule-metgen/blob/main/README.md#cmr-authentication-and-use-of-collection-metadata) and carry on! 

# 3. Raising MetGenC questions or issues
If you encounter problems related to MetGenC's use and/or functionality, please file an issue in the [GitHub](https://github.com/nsidc/granule-metgen/issues) repository. If you have questions, you're welcome to run those by Fitz.
![OPS Testing MetGenC (1)](https://github.com/user-attachments/assets/286a7f83-f128-47f2-ad14-82580b79be56)

# 4. I've installed MetGenC, now what?
Add details for running metgenc with netcdf, csv, geotiff, with or without browse.

# 5. Kion
Kion is your gateway to the AWS Console. To access the AWS dashboards, login to Kion. Navigate to `nsidc-app-cumulus-uat-7314 -> Cloud Access Roles` in the dropdown and choose NGAPShApplicationDeveloper, then , Web Access. This should take you to the AWS Dashboard. First thing: make sure to set it to us Oregon us-west-2, a.k.a. United States (Oregon). From here, you can launch the following:

* S3 - useful in that if data are shown here by UUID only (not time…for some unhelpful reason), you’ve just verifed that the data made it to the staging bucket ->Buckets->nsidc-cumulus-uat-ingest-staging->external->NSIDC-0081DUCk

* Kinesis - useful for checking that metgenc handed off data to AWS. Go to Data streams->nsidc-cumulus-uat-external_notification/Monitoring. The Incoming Data and PutRecord graphs, when you place your cursor within the actual graphs, should reflect signs of activity happening with your granules. 
    * If the graphs indicate that your files made it here, but you don’t see them in the Cumulus Dashboard, this likely indicates something is amiss with the collection configuration or rule.
    * Check the config and rule content against a collection known to be ingesting correctly. The ARN values (arn & logEventArn) using the same kinesis streams should be identical. If they aren’t that’s your problem. If they are identical, check for other problems (easiest to copy content and run a diff between that and a known-ingesting collection’s. 

* Step Functions - useful for looking at CUAT ingest failure details (easier to read here than from within the cumulus dashboard) as to what may be wrong with a collection’s rule or config details if ingest appears to barf. Open the Step Functions dashboard and navigate to: 
    * Step Functions/State machines/State machine: [nsidc-cumulus-uat-Ingest_UMMG](https://us-west-2.console.aws.amazon.com/states/home?region=us-west-2#/statemachines/view/arn:aws:states:us-west-2:941673577314:stateMachine:nsidc-cumulus-uat-Ingest_UMMG)
    * Look at the Executions list—if the granules you’ve tested ingesting are listed, click on one.
    * In the page that opens, click on the down triangle next to Cause to see if anything informative is noted, and also look at the execution in Graph View to see what step failed.




