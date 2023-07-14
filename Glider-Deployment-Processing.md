> [Wiki](https://github.com/rucool/glideradm/wiki) ▸ **Glider Deployment Processing**

# Contents
- [Binary to ASCII glider data file conversion](#binary-to-ascii-glider-data-file-conversion)

## Binary to ASCII Glider Data File Conversion

Glider data files are transferred to shore in a [proprietary binary data format](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer). The flight and science data file pairs must be converted to ascii and (optionally) merged to create an ASCII table file that is suitable for downstream processing. The following scripts, located in:

    > /home/glideradm/code/deployments

may be used to perform this conversion and fill in any gaps in processed data:

- **convert_deployment_binaries.sh**: convert and merge recent file pairs for a specified deployment or within a specified time window.
- **convert_missing_deployment_binaries.sh**: convert and merge missing file pairs for a specified deployment due to lags in transfer to shore.
