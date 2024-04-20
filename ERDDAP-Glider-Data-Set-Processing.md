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

### Create the \<dataset /\> XML fragment

### Update the ERDDAP catalog