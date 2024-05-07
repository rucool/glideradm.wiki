> [Wiki](https://github.com/rucool/glideradm/wiki) ▸ [Data Set Processing](https://github.com/rucool/glideradm/wiki/Data-Set-Processing) ▸ **ERDDAP Glider Data Set Processing**

Documentation on configuring data sets to be served via the [RU-COOL ERDDAP Test Server](http://slocum-test.marine.rutgers.edu/erddap).

__*2024-04-19 - TESTING PHASE*__: This entire process is currently being tested on the [RU-COOL ERDDAP Test Server](http://slocum-test.marine.rutgers.edu/erddap). Once tested, all data sets will be served on the [RU-COOL ERDDAP production server](http://slocum-data.marine.rutgers.edu/erddap).

# Contents

- [ERDDAP Server Location](#erddap-server-location)
- [Script Locations](#script-locations)
- [Data Set XML Location](#data-set-xml-location)
- [Processing Pipeline](#processing-pipeline)

## ERDDAP Server Location

The [RU-COOL ERDDAP Test Server](http://slocum-test.marine.rutgers.edu/erddap) is located on:

    titanic.marine.rutgers.edu

The ERDDAP catalog file (__*datasets.xml*__) is found in:

    /opt/tds/servers/slocum_test/content/erddap

## Script Locations

All top level bash scripts for adding a new data set to the ERDDAP server are located in:

    /home/glideradm/code/proc/erddap

The ERDDAP <dataset /> XML fragments are created using the python [ets]() package and are located in:

    /home/glideradm/code/ets/scripts

## Data Set XML Location

Files containing all glider data set <dataset /> XML markup are located in:

    /home/coolgroup/slocum/erddap-xml

All files ending in __*erddap.xml__ are concatenated and added to the ERDDAP server's dataset.xml file. Currently, this system is being tested on the [Slocum Data Test ERDDAP server](http://slocum-test.marine.rutgers.edu/erddap) before it will be moved to the [production Slocum data set ERDDAP server](https://slocum-data.marine.rutgers.edu/erddap/index.html).

## Processing Pipeline

The following steps are completed in order to serve a new data set on the ERDDAP server:

1. [Inspection of NetCDF files to create an ERDDAP variable definitions](#create-the-erddap-variable-definitions-file)
2. [Creation of the data set's <dataset /> XML fragment](#create-the-dataset--xml-fragment)
3. [Updating the ERDDAP server's datasets.xml file](#update-the-erddap-catalog)

### Create the ERDDAP variable definitions file

ERDDAP only serves data sets for which a <dataset /> XML fragment is present in the datasets.xml file.  This <dataset /> entry contains a description of the dataset, variables and associated metadata. See the official [detailed description of the datasets.xml file]() for details. At a minimum, the following information must be included in the <dataset /> XML markup:

1. Source variable name
2. Data type of the variable

We've written a script:

    /home/glideradm/proc/erddap/build_erddap_var_defs.sh

that scans all source NetCDF files and creates a YAML file describing each variable. This file is required in order to [create the <dataset /> XML fragment](#create-the-dataset--xml-fragment) in order for the data set to be served.

Type:

    /home/glideradm/proc/erddap/build_erddap_var_defs.sh -h

for usage details.

The script runs on the [glideradm arctic crontab](https://github.com/rucool/glideradm/tree/main/crontabs) and, by default, creates the variable definition files for all actively deployed gliders.  The resulting variable definition files are located in:

    /home/coolgroup/slocum/deployments/YYYY/GLIDER-YYYYmmddTHHMM/config/DATATYPE


### Create the \<dataset /\> XML fragment

Once the ERDDAP NetCDF variable definitions file(s) [have been created](#create-the-erddap-variable-definitions-file), these files are used to create the corresponding <dataset /> XML fragment that is added to the datasets.xml file.  Creation of the <dataset /> XML fragments is done by:

    /home/glideradm/proc/erddap/create_deployment_dataset_xml.sh

This script uses a jinja template and the the variable definitions file to generate the <dataset /> XML fragment suitable for adding to the datastes.xml ERDDAP catalog.

Type:

    /home/glideradm/proc/erddap/create_deployment_dataset_xml.sh -h

for usage details.

The script runs on the [glideradm arctic crontab](https://github.com/rucool/glideradm/tree/main/crontabs) and creates all missing <dataset /> XML fragment files for all currently deployed gliders.

### Update the ERDDAP catalog