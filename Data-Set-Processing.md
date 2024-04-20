> [Wiki](https://github.com/rucool/glideradm/wiki) ▸ **Data Set Processing**

Discussion and details on the automated and manual glider data processing pipeline for data sets managed by RU-COOL. The following discussion pertains to the __glideradm__ user.

# Contents
- [Background](#background)
- [Raw Data File Processing](https://github.com/rucool/glideradm/wiki/Glider-Raw-Data-File-Processing)
- [Data Set Administration and Management](#data-set-administration-and-management)
- [Deployments Database](#deployment-database)
- [Processing Pipeline](#processing-pipeline)
- [Serving Processed Glider Data Sets via ERDDAP](https://github.com/rucool/glideradm/wiki/ERDDAP-Glider-Data-Set-Processing)

## Background

All top-level processing scripts can be found in:

    > /home/glideradm/code/proc

## Data Set Administration and Management

The __slocum_gpt__ database contains registered deployments and the parsed surface dialog records. The glider surface dialog files are parsed and inserted into the __slocum_gpt__ database as individual surface events. The following scripts and cronjobs are used to do the following:

1. Mirror the contents of the dockserver machine to:

        /home/coolgroup/gliderData/dockserver-mirrors/gliders

This is done via a cronjob, run as user __kerfoot__:

__TODO: run as user glideradm__

        0,5,10,15,20,25,30,36,40,45,50,55 * * * * /home/kerfoot/slocum/rucool/cron-mirrorDsvr.sh;

2. Parse and insert new or modified surface dialog files into the __slocum_gpt__ database:

        */3 * * * * /home/glideradm/code/sfmc/update_sfmc.sh > /home/glideradm/logs/update_sfmc.sh.log 2>&1;

3. Initialize newly registered deployments:

Initialize a newly registered deployment by creating the data set location:

        0,10,20,30,40,50 * * * * /home/glideradm/code/deployments/init_deployments.sh > /home/glideradm/logs/init_deployments.sh.log 2>&1;

4. Copy all relevant binary data files and surface dialog files to the deployment data set location:

        5,20,35,50 * * * * /home/glideradm/code/deployments/cron-manage_deployments.sh;

5. Convert and merge any missing .sbd & .tbd files to ASCII for all registered active deployments:
 
        15,45 * * * * /home/glideradm/code/deployments/cron-convert_missing_deployment_binaries.sh;

At this point, we have everything we need to do downstream data set processing.

## Deployments Database

## Processing Pipeline
