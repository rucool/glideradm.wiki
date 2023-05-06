> [Wiki](https://github.com/rucool/glideradm/wiki) ▸ **Deployment Web Page ERDDAP Imagery**

Documentation on creating static images of measured glider geophysical parameters from the [RU-COOL Glider Data ERDDAP Server](http://slocum-data.marine.rutgers.edu/erddap/index.html).

# Contents
- [erddapgraph repository](#erddapgraph-github-repository)
- [Plotting Scripts](#plotting-scripts)
    - [Time Series Plots](#time-series-plots)
    - [Profile Plots](#profile-plots)

## erddapgraph Github repository

Glider geophysical parameter profile and time-series plots are created with bash shell script wrappers around python scripts in the [erddapgraph](https://github.com/kerfoot/erddapgraph) repository.

## Plotting Scripts

Wrapper scripts for creating the glider geophysical parameter profile and time series plots for active glider deployments are located in:

    /home/glideradm/code/imagery/rucool

and cron logs are written to individual files, containing the name of the wrapper script, can be found in:

    /home/glideradm/logs

### Time Series Plots

See the most recent [crontab](https://github.com/rucool/glideradm/tree/main/crontabs) for current scheduling.

Time series plots of geophysical parameters are created using the __*create_deployment_timeseries_erddap_imagery.sh*__ shell script. Full documentation and available options can be found using:

    > create_deployment_timeseries_erddap_imagery.sh -h

The default behavior of this script is to create full time series plots, using the measured _**depth**_ variable, for the all geophysical parameters contained in:

    /home/glideradm/erddapgraph/config/erddap_plot_vars.yml

By default, only active deployments are processed:

    > create_deployment_timeseries_erddap_imagery.sh

The __-h HOURS__ can be used to plot only the last __HOURS__ of time series data.  For example, to plot time series of the last 48 hours of one or more geophysical parameters:

    > create_deployment_timeseries_imagery.sh -t 48

Imagery for one or more deployments (active or recovered) can be created by specifying the deployment names on the command line.

    > create_deployment_timeseries_erddap_imagery.sh DEPLOYMENT_NAME [DEPLOYMENT_NAME2]...

The resulting images are written to the deployment data set location:

    /home/coolgroup/slocum/deployments/YYYY/glider-YYYYmmddTHHMM/imagery/erddap/synoptic/timeseries

or:

    /home/coolgroup/slocum/deployments/YYYY/glider-YYYYmmddTHHMM/imagery/erddap/latest/timeseries

The first location is for full time series and the second location is of images written using the __-h HOURS__ option.

Time series images plotted versus the _**depth_interpolated**_ depth variable are created by specifying the -i option.

### Profile Plots

See the most recent [crontab](https://github.com/rucool/glideradm/tree/main/crontabs) for current scheduling.

Profile plots of geophysical parameters are created using the __*create_deployment_profile_erddap_imagery.sh*__ shell script. Full documentation and available options can be found using:

    > create_deployment_profile_erddap_imagery.sh -h

The default behavior of this script is to create full time series plots, using the measured _**depth**_ variable, for the all geophysical parameters contained in:

    /home/glideradm/erddapgraph/config/erddap_plot_vars.yml

By default, only active deployments are processed:

    > create_deployment_profile_erddap_imagery.sh

The __-h HOURS__ can be used to plot only the last __HOURS__ of profiles.  For example, to plot the last 48 hours of profiles for one or more geophysical parameters:

    > create_deployment_profile_imagery.sh -t 48

Imagery for one or more deployments (active or recovered) can be created by specifying the deployment names on the command line.

    > create_deployment_profile_erddap_imagery.sh DEPLOYMENT_NAME [DEPLOYMENT_NAME2]...

The resulting images are written to the deployment data set location:

    /home/coolgroup/slocum/deployments/YYYY/glider-YYYYmmddTHHMM/imagery/erddap/synoptic/profile

or:

    /home/coolgroup/slocum/deployments/YYYY/glider-YYYYmmddTHHMM/imagery/erddap/latest/profile

The first location is for full time series and the second location is of images written using the __-h HOURS__ option.

Time series images plotted versus the _**depth_interpolated**_ depth variable are created by specifying the -i option.