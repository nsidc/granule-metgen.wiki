This document contains a variety of references such as links to GitHub, Pypi, Kion/AWS, and Cumulus worlds; how to create the long-term access keys (LTAKs)required for MetGenC to communicate to AWS, and tips for troubleshooting ingest errors.

# Links to Pypi, GitHub, Kion (AWS), and Cumulus Dashboard
Pypi: https://pypi.org/project/nsidc-metgenc/  

GitHub (main): https://github.com/nsidc/granule-metgen 

GitHub (issue-filing): https://github.com/nsidc/granule-metgen/issues 

GitHub (config file): [granule-metgen/fixtures at main · nsidc/granule-metgen](https://github.com/nsidc/granule-metgen/tree/main/fixtures) 

Sample data staging location for testing with MetGenC: https://staging-http.apps.int.nsidc.org/staging/SAMPLE_DATA/DUCk_project/NSIDC-0081DUCk/ 

Kion (gateway to the assorted AWS dashboards): https://cloud.earthdata.nasa.gov/ 

Cumulus Dashboard: https://dashboard.nsidc.uat.earthdata.nasa.gov/

For MetGenC installation instructions, and to read and view examples for running MetGenC, the Pypi page is intended to be a one-stop-shop for this. However, there are two metgenc-related tasks not really within the purview of the Pypi documentation (= comparable to the GitHub README.md content) which are covered in this document, along with fledgling troubleshooting tips. Read on!

# Fleshing out MetGenC directory structure in your virtual environment:
## 1. Make directories in which to store input/output files for MetGenC

The default directory structure you'll see in your venv following installation of MetGenC
```
drwxr-xr-x  28 afitzger  staff  896 Feb 20 17:25 bin
drwxr-xr-x   3 afitzger  staff   96 Feb 20 17:24 include
drwxr-xr-x   3 afitzger  staff   96 Feb 20 17:24 lib
-rw-r--r--   1 afitzger  staff  295 Feb 20 17:24 pyvenv.cfg
```

You’ll need a few more directories in order to locally store sample files for ingest testing, a configuration file, and the output files MetGenC creates. The example below shows the directories created for this purpose:

/data --Copy the NSIDC0081-DUCk data files into this /data directory from the [sample data staging location](http://staging-http.apps.int.nsidc.org/staging/SAMPLE_DATA/).

/init --To start, you can either copy the test.ini config from [GitHub](https://github.com/nsidc/granule-metgen/tree/issue-103/fixtures) to use as a template and edit to meet your needs, or create one from scratch by running metgenc init -c init/<name of config file to create>.ini*.

/output --Once you make this dir, add to it two subdirectories. :

      /cnm
      /ummg

The cnm and ummg directories will be populated by MetGenC when the metgenc process command is run.


## Example directory structure with populated input/output data directories
The directories I’ve created as explained above, indicated by ** and using tree to show their contents once populated:
```
drwxr-xr-x  27 afitzger  staff    864 Jan  9 16:58 bin
drwxr-xr-x   5 afitzger  staff    160 Jan 21 16:01 data**
drwxr-xr-x   3 afitzger  staff     96 Dec 24 08:32 include
drwxr-xr-x   3 afitzger  staff     96 Dec 24 08:42 init**
drwxr-xr-x   3 afitzger  staff     96 Dec 24 08:32 lib
-rw-r--r--   1 afitzger  staff  12577 Dec 24 08:50 metgenc.log
drwxr-xr-x   5 afitzger  staff    160 Dec 24 08:43 output**
-rw-r--r--   1 afitzger  staff    294 Dec 24 08:32 pyvenv.cfg
The metgenc.log file will be created automatically as soon as any MetGenC command is run.
$ tree data (with files I've copied from the SAMPLE_DATA/DUCk_project directory)
data
└── 0081DUCk
   ├── NSIDC0081_SEAICE_PS_N25km_20211101_v2.0_DUCk.nc
   ├── NSIDC0081_SEAICE_PS_S25km_20211103_v2.0_DUCk.nc
   └── NSIDC0081_SEAICE_PS_S25km_20211105_v2.0_DUCk.nc
$ tree init (empty until either "metgenc init" is run OR the granule-metgen/fixtures/test.ini from GitHub, or a different .ini, is copied/pasted here)
init
└── test.ini 
$ tree output 
output (ummg will be populated by MetGenC after "metgenc process" is run, with or without the dry run option, and cnm will be created when write_cnm_file = True)
 ├──cnm**
 └──ummg**

```
