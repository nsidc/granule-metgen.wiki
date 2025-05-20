This document contains a variety of references such as links important webpages and reference documents; AWS long-term access key (LTAKs)setup,  for to communicate to AWS, and tips for troubleshooting MetGenC ingest errors.

# Table of contents
- [1. Links to related webpages and documentation](#1-links-to-related-webpages-and-documentation)
- [2. Fleshing out MetGenC directory structure and AWS credentials](#2-fleshing-out-metgenc-directory-structure-and-aws-credentials)
  * [2.1 Create directories for MetGenC input and output files](#21-create-directories-for-metgenc-input-and-output-files)
    * [2.1.1 Example directory structure](#211-example-directory-structure)
  * [2.2 Generate AWS long-term access key (LTAK)](#22-generate-aws-long-term-access-key)
- [3. Example configuration file](#3-example-configuration-file)

# 1. Links to related webpages and documentation
Pypi: https://pypi.org/project/nsidc-metgenc/  

GitHub (main): https://github.com/nsidc/granule-metgen 

GitHub (issue-filing): https://github.com/nsidc/granule-metgen/issues 

GitHub (config file): [granule-metgen/fixtures at main · nsidc/granule-metgen](https://github.com/nsidc/granule-metgen/tree/main/fixtures) 

Sample data staging location for testing with MetGenC: https://staging-http.apps.int.nsidc.org/staging/SAMPLE_DATA/DUCk_project/NSIDC-0081DUCk/ 

Kion (gateway to the assorted AWS dashboards): https://cloud.earthdata.nasa.gov/ 

UMM-G Granule-Level Metadata Content and Structure Guidelines for Cumulus Ingest v1.2 (Operational): https://nsidc.atlassian.net/wiki/x/awBLFw

Cloud Notification Mechanism (CNM) Messages Content and Structure Guidelines for Cumulus Ingest v1.2 (Operational): https://nsidc.atlassian.net/wiki/x/RwBLFw

# 2. Fleshing out MetGenC directory structure and AWS credentials 
There are two MetGenC-related tasks that don't fall within the purview of MetGenC's documentation: some manual directory creation beyond what's installed in your virtual environment (venv) when MetGenC is installed; and creating and populating AWS credentials and config files.

## 2.1 Create directories for MetGenC input and output files

The default directory structure you'll see in your venv following installation of MetGenC
```
drwxr-xr-x  28 afitzger  staff  896 Feb 20 17:25 bin
drwxr-xr-x   3 afitzger  staff   96 Feb 20 17:24 include
drwxr-xr-x   3 afitzger  staff   96 Feb 20 17:24 lib
-rw-r--r--   1 afitzger  staff  295 Feb 20 17:24 pyvenv.cfg
```

You’ll need to add more directories in order to locally store data files for ingest, a configuration file, and the json output files MetGenC will create. The example below shows the directories that need to be manually created by an operator:

/data --Copy the NSIDC0081-DUCk data files into this /data directory from the [sample data staging location](http://staging-http.apps.int.nsidc.org/staging/SAMPLE_DATA/).

/init --To start, you can either copy the test.ini config from [GitHub](https://github.com/nsidc/granule-metgen/tree/issue-103/fixtures) to use as a template and edit to meet your needs, or create one from scratch by running metgenc init -c init/<name of config file to create>.ini*.

/output --Once you make this directory, create the following two subdirectories. :

      /cnm
      /ummg

The cnm and ummg directories will be populated by MetGenC when the `metgenc process` command is run.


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
   ├── NSIDC0081_SEAICE_PS_N25km_20211101_v2.0_DUCk.nc
   ├── NSIDC0081_SEAICE_PS_S25km_20211103_v2.0_DUCk.nc
   └── NSIDC0081_SEAICE_PS_S25km_20211105_v2.0_DUCk.nc
└──init (empty until either "metgenc init" is run to generate a configuration file OR the granule-metgen/fixtures/test.ini from GitHub, or a different .ini, is copied/pasted here)
   └── test.ini 
└──output (ummg will be populated by MetGenC after "metgenc process" is run, with or without the dry run option, and cnm will be created and/or populated when your data set's config file contains `write_cnm_file = True`)
   ├── cnm**
   └── ummg**

```

## 2.2 Generate AWS long-term access key
Running the `metgenc process` command transmits cnm-s messages to AWS to kick off ingest of data and metadata to Cumulus UAT (CUAT), i.e. end-to-end ingest. Before doing this, you'll need to make sure you’ve set up and sourced an AWS long-term access key (LTAK) in your active virtual environment. At the moment, CUAT is the only relevant environment you need to set up.

You’ll likely need to create an LTAK even if you already have one generated for CUAT, as you’ll have to paste your Secret Access Key into your .aws/credentials file*, and unless you have it saved somewhere handy, your only chance to copy it is at the time it’s generated in Kion. 

*Hint*: If you use KeePass/or another password manager, you can add your CUAT LTAK to it and set an expiration date. LTAKs expire every 60 days, so the expiration date acts as a handy reminder you need to create a new LTAK.

### 2.2.1 To create an LTAK:
1. Make sure you’re on the NSIDC VPN

2. Sign onto [Kion](https://nsidc.atlassian.net/wiki/spaces/TECHS/pages/840433695/MetGenC+Ancillary+Resources#kion) and go to the nsidc-app-cumulus-uat-7314 Project page. *Hint*: If nsidc-app-cumulus-uat-7314 isn’t in your Favorites, you can use the search bar to quickly find this Project link. Once there, click the star icon once in the Project to save it to your Favorites for quick access in the future.

3. Click the Cloud Management tab.

4. Click the AWS Long-Term Access Keys sub-tab.

Here, regardless of whether you see `No Long-Term Access Keys` reported or if you see the Key ID associated to your account, you’ll still need to create a new key since that’s the only time you’re able to copy the Secret Access Key content to paste it into your credentials file.

5. On the right of the AWS Long-Term Access Keys pane, click the stacked dots (⋮) and click `Create AWS long-term access keys` 

6. Click the account listed under the first dropdown `nsidc-app-cumulus-uat-7314 (941673577314)`, and under the second dropdown, choose `NGAPShApplicationDeveloper`, then complete the process by clicking the `Generate API Key` button.

7. The `Success!` popup provides you your only opportunity to copy the Secret Access Key. Hover over the secret key, choose to copy it and paste it into your credentials file as the value of the aws_secret_access_key, then copy/paste the API Key ID as the value of the aws_access_key_id

**NOTE**: once the “Success!” popup is closed, so is your window of opportunity to copy the Secret Access Key! If anything went sideways when copying it, or your didn’t copy it, you’ll have to create another LTAK to give yourself another chance to copy it.

Reminder: as noted in the GitHub and pypi documentation, your AWS credentials and config files live in a hidden directory (.aws) at the root of your VM:

``` 
ls -l ~/.aws
total 16
-rw-------  1 afitzger  staff  166 Oct 10 16:54 config
-rw-------  1 afitzger  staff  363 Jan 27 12:03 credentials
```

### Example credentials file content
The pypi documentation suggests [default] as the profile name, however I prefer something a little more meaningful to me since in the future, we’ll be running MetGenC in both CUAT and CPROD environments. Thus, the following shows that I’ve chosen the name `[cumulus-uat]`. 

```
[cumulus-uat]
aws_access_key_id = <paste API Key ID>
aws_secret_access_key = <paste secret key here>
```

When ingesting to CPROD becomes relevant, you can also edit to add those in details for this file for [cumulus-prod].

Save your credentials file and set up your config file.

Example config file content
This echos the same profile name, although in the config file the profile name actually includes the word “profile” followed by a space and then the exact name you used in your credentials file:

```
[profile cumulus-uat]
region = us-west-2
output = json
```

Again, [profile cumulus-prod] details can be added to this file when relevant.

With these files created and populated, you’re ready to head back to the [pypi](https://pypi.org/project/nsidc-metgenc/) page and pick back up with the MetGenC tips and usage instructions. 


