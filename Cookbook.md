> [Wiki](https://github.com/rucool/glideradm/wiki) ▸ **Cookbook**

Documentation on fixes for specific issues that crop up in the glider data processing and image creation pipeline.

# Recipes
- [Database Shortcuts](#database-shortcuts)
- [ERDDAP plots and missing _FillValues](#erddap-plots-and-missing-_fillvalues)

## Database Shortcuts

    Added: 2023-07-14 @kerfoot

There are 2 functions defined in the __*glideradm*__ .bash_profile to query the 2 deployment databases for the currently deployed gliders. These functions are accessible once you log in as glideradm:

- __*coolops_deployed*__: displays deployment information for the gliders currently deployed in the old coolops database. This database is __*ONLY*__ used to create the legacy deployment kmz files.
- __*sfmc_deployed*__: displays deployment information for the gliders currently deployed in the new sfmc database that is used to populate the [deployed web pages](https://marine.rutgers.edu/cool/data/gliders/deployments/)

## ERDDAP Plots and Missing _FillValues

    Added: 2023-05-09T11:46 @kerfoot

__Scenario__: The color maps on [glider imagery plots](https://marine.rutgers.edu/cool/data/gliders/deployments/) look skewed, i.e.:

![ru32-20230330T1626 Temperature Time Series](https://github.com/rucool/glideradm/blob/main/img/ru32-20230330T1626-profile-sci-rt_temperature_ts_largePng.png)

__Cause__: The [RUCOOL Slocum Glider ERDDAP Data Server](http://slocum-data.marine.rutgers.edu/erddap/tabledap/index.html?page=1&itemsPerPage=1000) is configured to read global and variable metadata from the most recently modified NetCDF file. NetCDF files are created by converting and [merging the raw glider binary file pairs (.sbd and .tbd) into a single ASCII file containing both the flight and science sensors/variables](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer). If a glider surfaces and sends an .sbd file, but does not send the corresponding .tbd file, the measured science variables will not be found in the output NetCDF file served by ERDDAP. As such, the variable specific _FillValues (9.96921e+36f in this case) for a particular sensor are interpreted as valid temperature values and the color maps on the corresponding image will use the _FillValue as the maximum temperature value.

__Solution__:

The [glideradm ERDDAP plotting routines](https://github.com/rucool/glideradm/wiki/Deployment-Web-Page-ERDDAP-Imagery#plotting-scripts) will search for, load and use plotting configuration parameters in a file located here:

    /home/coolgroup/slocum/deployments/YYYY/GLIDER-YYYYmmddTHHMM/config/plot.yml

Here is an example entry in this file that specifies the currently accepted paramters:

    temperature:
        min: MINIMUM_TEMPERATURE_VALUE
        max: MAXIMUM_TEMPERATURE_VALUE
        _FillValue: NetCDF VARIABLE FILL VALUE

We'll use the ___FillValue__ parameter to define the variable specific ___FillValue__ for the temperature variable:

    temperature:
        _FillValue: 9.96921e+36f

With the _FillValue defined, the resulting image looks correct:

![ru32-20230330T1626 _FillValue adjusted temperature](https://github.com/rucool/glideradm/blob/main/img/ru32-20230330T1626-profile-sci-rt_temperature_ts_largePng_fixed.png)

But, how do we find the appropriate ___FillValue__ for the temperature variable in this data set? We do it by examining one or more NetCDFs in the ERDDAP data set file location. For [this data set](), the files are located in:

    /home/coolgroup/slocum/deployments/2023/ru32-20230330T1626/data/out/nc/sci-profile/rt

We need to find a NetCDF file that contains the defined temperature variable.  To do this, I typically run an ls -l command and look at file sizes, i.e.:

    $ ls -l | tail -10
    -rw-rw-r--. 1 kerfoot   scott 360K May  9 01:45 ru32_20230508T184303Z_sbd.nc
    -rw-rw-r--. 1 kerfoot   scott 357K May  9 01:45 ru32_20230508T200217Z_sbd.nc
    -rw-rw-r--. 1 kerfoot   scott 383K May  9 01:45 ru32_20230508T212521Z_sbd.nc
    -rw-rw-r--. 1 kerfoot   scott 363K May  9 01:45 ru32_20230508T224954Z_sbd.nc
    -rw-rw-r--. 1 kerfoot   scott 360K May  9 07:45 ru32_20230509T002834Z_sbd.nc
    -rw-rw-r--. 1 kerfoot   scott 362K May  9 07:45 ru32_20230509T014918Z_sbd.nc
    -rw-rw-r--. 1 kerfoot   scott 382K May  9 07:45 ru32_20230509T031317Z_sbd.nc
    -rw-rw-r--. 1 kerfoot   scott 364K May  9 07:45 ru32_20230509T043740Z_sbd.nc
    -rw-rw-r--. 1 kerfoot   scott 132K May  9 11:45 ru32_20230509T073816Z_sbd.nc
    -rw-rw-r--. 1 kerfoot   scott 133K May  9 11:45 ru32_20230509T090108Z_sbd.nc

The last 2 files are significantly smaller than the previous 8.  So, let's look at __ru32_20230509T043740Z_sbd.nc__. We can do this using the following script:

    /home/glideradm/code/ets/scripts/get_nc_var_defs.sh

As with other glideradm scripts, full documentation can be read by typing:

    > /home/glideradm/code/ets/scripts/get_nc_var_defs.sh -h

The script scans one or more specified NetCDF files and dumps the variable name, data type and _FillValue for all variables in the NetCDF file:

    > /home/glideradm/code/ets/scripts/get_nc_var_defs.sh -c -s /home/coolgroup/slocum/deployments/2023/ru32-20230330T1626/data/out/nc/sci-profile/rt/ru32_20230509T043740Z_sbd.nc 2>/dev/null | grep '^temperature,'
    temperature,float,9.96921e+36f

Copy the ___FillValue__ (3rd column) into the plot.yml file using the syntax shown above and save the file. All subsequent plots will use this ___FillValue__ when creating the imagery.

The __get_nc_var_defs.sh__ script prints these results as valid yaml by default.  We used the -c option to print it as comma-separated value records to make it easier to parse the output, but here's an example of the temperature definition with the default yaml output:

    > /home/glideradm/code/ets/scripts/get_nc_var_defs.sh -s /home/coolgroup/slocum/deployments/2023/ru32-20230330T1626/data/out/nc/sci-profile/rt/ru32_20230509T043740Z_sbd.nc 2>/dev/null
    
    - name: temperature
      dtype: float
      attrs:
        _FillValue: 9.96921e+36f


