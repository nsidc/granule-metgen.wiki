This document contains a variety of references such as links to GitHub, Pypi, Kion/AWS, and Cumulus worlds; how to create the long-term access keys (LTAKs)required for MetGenC to communicate to AWS, and tips for troubleshooting ingest errors.

# Table of contents
- [1. Links to Pypi, GitHub, Kion (AWS), and Cumulus Dashboard](#-links)
- [

# 1. Links to Pypi, GitHub, Kion (AWS), and Cumulus Dashboard
Pypi: https://pypi.org/project/nsidc-metgenc/  

GitHub (main): https://github.com/nsidc/granule-metgen 

GitHub (issue-filing): https://github.com/nsidc/granule-metgen/issues 

GitHub (config file): [granule-metgen/fixtures at main · nsidc/granule-metgen](https://github.com/nsidc/granule-metgen/tree/main/fixtures) 

Sample data staging location for testing with MetGenC: https://staging-http.apps.int.nsidc.org/staging/SAMPLE_DATA/DUCk_project/NSIDC-0081DUCk/ 

Kion (gateway to the assorted AWS dashboards): https://cloud.earthdata.nasa.gov/ 

Cumulus Dashboard: https://dashboard.nsidc.uat.earthdata.nasa.gov/

# 2. Fleshing out MetGenC directory structure in a new virtual environment 
There are two MetGenC-related tasks not within the purview of the Pypi documentation (a.k.a., granule-metgen's GitHub README.md):

## 2.1 Create directories in which to store input/output files for MetGenC:

The default directory structure you'll see in your venv following installation of MetGenC
```
drwxr-xr-x  28 afitzger  staff  896 Feb 20 17:25 bin
drwxr-xr-x   3 afitzger  staff   96 Feb 20 17:24 include
drwxr-xr-x   3 afitzger  staff   96 Feb 20 17:24 lib
-rw-r--r--   1 afitzger  staff  295 Feb 20 17:24 pyvenv.cfg
```

You’ll need a few more directories in order to locally store sample files for ingest, a configuration file, and the output files MetGenC creates. The example below shows the directories created for this purpose:

/data --Copy the NSIDC0081-DUCk data files into this /data directory from the [sample data staging location](http://staging-http.apps.int.nsidc.org/staging/SAMPLE_DATA/).

/init --To start, you can either copy the test.ini config from [GitHub](https://github.com/nsidc/granule-metgen/tree/issue-103/fixtures) to use as a template and edit to meet your needs, or create one from scratch by running metgenc init -c init/<name of config file to create>.ini*.

/output --Once you make this dir, create the following two subdirectories. :

      /cnm
      /ummg

The cnm and ummg directories are populated by MetGenC when the `metgenc process` command is run.


### 2.1.1 Example directory structure with populated input/output data directories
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
└──output (ummg will be populated by MetGenC after "metgenc process" is run, with or without the dry run option, and cnm will be created when write_cnm_file = True)
   ├── cnm**
   └── ummg**

```
### 2.1.2 Example configuration file content from NSIDC-0081DUCk testing
In the configuration file, whether copied from GitHub or elewhere and edited manually or via the metgenc init command, the elements marked below by *** are required to be accurately populated by the operator:
```
[Source]
data_dir = ./data/0081DUCk*** (this must reflect the name of this directory in your venv or metgenc won't run successfully)

[Collection]
auth_id = NSIDC-0081DUCk***   (this will be validated and must match the CUAT collection value or ingest will fail)
version = 2***                (this will be validated and must match the CUAT collection version or ingest will fail)
provider = NSIDC DPT          (this is NOT a validated term. It's only meant to id the source of the data set being ingested, e.g., external data producer's name, or simply made redundant with the collection's AuthID)

[Destination]
local_output_dir = output***  (this must reflect the name of this directory in your venv or metgenc won't run successfully)
ummg_dir = ummg***            (this must reflect the name of this directory in your venv or metgenc won't run successfully)
kinesis_stream_name = nsidc-cumulus-${environment}-external_notification (DO NOT change)
staging_bucket_name = nsidc-cumulus-${environment}-ingest-staging  (DO NOT change)
write_cnm_file = True         (entirely the operator's choice, change at will)
overwrite_ummg = True         (entirely the operator's choice, change at will)

[Settings]
checksum_type = SHA256  (DO NOT change)
```
It’s recommended that when initially testing a data set end-to-end or with the dry run option, to set `write_cnm_file = True` to facilitate validating that they contain everything you expect them to, and correctly so since if set to `write_cnm_file = False`, they won’t be written locally to your /output/cnm directory. Once a few files has been tested and proven to ingest successfully into CUAT, then editing the config file to set 'write_cnm_file = False' is beneficial since this will keeps cnm files from piling up during data ingest.

## 2.2 Generate AWS Long-Term Access Keys (LTAK)
Before running metgenc “end-to-end”—which is how one deposits data, metadata, and transmits cnm-s messages to AWS and ultimately kicks off ingest to Cumulus UAT (CUAT) via the process command—you will need to make sure you’ve set up and sourced an AWS LTAK in your active virtual environment. At the moment, CUAT is the only relevant environment you need to set up.

You’ll need to create an LTAK even if you already have one generated for CUAT since you’ll have to copy the Secret Access Key and paste it into your .aws/credentials file*, and your only chance to copy it is at the time it’s created in Kion. 

*Hint*: If you use KeePass/or another password manager, you can add your CUAT LTAK to it and set an expiration date. LTAKs expire every 60 days, so the expiration date acts as a handy reminder you need to create a new LTAK.
