> [Wiki](https://github.com/rucool/glideradm/wiki) ▸ [Data Set Processing](https://github.com/rucool/glideradm/wiki/Data-Set-Processing) ▸ **ERDDAP Glider Data Set Processing**

Documentation on configuring data sets to be served via the [RU-COOL ERDDAP Test Server](http://slocum-test.marine.rutgers.edu/erddap).

__*2024-04-19 - TESTING PHASE*__: This entire process is currently being tested on the [RU-COOL ERDDAP Test Server](http://slocum-test.marine.rutgers.edu/erddap). Once tested, all data sets will be served on the [RU-COOL ERDDAP production server](http://slocum-data.marine.rutgers.edu/erddap).

# Contents

- [ERDDAP Server Location](#erddap-server-location)
- [Script Locations](#script-locations)
- [Data Set XML Location](#data-set-xml-location)
- [Processing Pipeline](#processing-pipeline)
- [Modifying Existing Data Set Configurations](#modifying-existing-data-set-configurations)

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

This script will skip creating a variable definitions file if it already exists. The script has a -c (--clobber) option to clobber an existing variable definitions file if it already exists.

### Create the \<dataset /\> XML fragment

Once the ERDDAP NetCDF variable definitions file(s) [have been created](#create-the-erddap-variable-definitions-file), these files are used to create the corresponding <dataset /> XML fragment that is added to the datasets.xml file.  Creation of the <dataset /> XML fragments is done by:

    /home/glideradm/proc/erddap/create_deployment_dataset_xml.sh

This script uses a jinja template and the the variable definitions file to generate the <dataset /> XML fragment suitable for adding to the datastes.xml ERDDAP catalog. 

Type:

    /home/glideradm/proc/erddap/create_deployment_dataset_xml.sh -h

for usage details.

The python package that creates the XML files is located at:

    /home/glideradm/code/ets

and contains a file:

    /home/glideradm/code/ets/src/ioos_categories.yml

This file contains variable names mapped to their respective [IOOS category](https://coastwatch.pfeg.noaa.gov/erddap/download/setupDatasetsXml.html#ioos_category) as defined by ERDDAP. When a new variable is added to a NetCDF file, the variable name and the ioos category should be added so that the correct category is specified in the XML markup as a variable attribute, i.e.:

    VARIABLE_NAME:ioos_category = "CATEGORY"

The script runs on the [glideradm arctic crontab](https://github.com/rucool/glideradm/tree/main/crontabs) and creates all missing <dataset /> XML fragment files for all currently deployed gliders.

The script will skip creating a <dataset /> XML fragement if it already exists. The script has a -c (--clobber) option to clobber an existing <dataset /> XML fragment if it already exists.



### Update the ERDDAP catalog

All RU-COOL ERDDAP servers are run on:

    titanic.marine.rutgers.edu

The corresponding tomcat instances for each ERDDAP servers are located at:

    /opt/tds/servers

and the corresponding locations of the server logs, flag locations, etc., are located at:

    /opt/tds/tmp

The datasets.xml file, located at:

    /opt/tds/servers/SERVER_NAME/content/erddap/datasets.xml

This file must include a <dataset /> XML fragement for each data set that is to be served. This file is created by concatenating the following files, located in:

    /home/coolgroup/slocum/erddap-xml

1. header.xml: The header of the datasets.xml file
2. All of the *erddap.xml files describing each data set
3. footer.xml: The footer of the datasets.xml file

This process is performed by:

    /home/glideradm/proc/erddap/build_erddap_catalog.sh

which is run on the __glideradm titanic crontab__.

__*IMPORTANT*__: This script __MUST__ be run on titanic as the datasets.xml catalog file is found on this server.

The script runs once/hour on the __glideradm titanic crontab__.

### Modifying Existing Data Set Configurations

Since the ERDDAP datasets.xml file is created by [concatenating all existing *erddap.xml files](#update-the-erddap-catalog), any modifications to the XML markup for a single data set can be implemented by editing the corresponding <dataset /> XML snippet contained in the files located in:

    /home/coolgroup/slocum/erddap-xml

The changes will reflected after the [datasets.xml file is updated](#update-the-erddap-catalog). For example, if we want to remove a data set from the current ERDDAP datasets list, we can change the following line in the corresponding <dataset /> XML snippet:

    <dataset type="EDDTableFromNcCFFiles" datasetID="blue-20240422T1450-trajectory-raw-rt" active="true">

to:

    <dataset type="EDDTableFromNcCFFiles" datasetID="blue-20240422T1450-trajectory-raw-rt" active="false">

Once the datasets.xml file is regenerated, the data set will be removed from the list of available data sets after the next major LoadDatasets process completes.