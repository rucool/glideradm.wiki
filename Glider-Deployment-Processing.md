> [Wiki](https://github.com/rucool/glideradm/wiki) ▸ **Glider Deployment Processing**

# Contents
- [Binary to ASCII glider data file conversion](#binary-to-ascii-glider-data-file-conversion)
- [Decompressing compressed files](#decompression)

## Binary to ASCII Glider Data File Conversion

Glider data files are transferred to shore in a [proprietary binary data format](https://github.com/kerfoot/spt/wiki/Slocum-Glider-Data-File-Primer). The flight and science data file pairs must be converted to ascii and (optionally) merged to create an ASCII table file that is suitable for downstream processing. The following scripts, located in:

    > /home/glideradm/code/deployments

may be used to perform this conversion and fill in any gaps in processed data:

- **convert_deployment_binaries.sh**: convert and merge recent file pairs for a specified deployment or within a specified time window.
- **convert_missing_deployment_binaries.sh**: convert and merge missing file pairs for a specified deployment due to lags in transfer to shore.

## Decompression

Onboard compression of data and log files was implemented in gliderDOS version 10.*. Once file compression is enabled, all subsequently created files will be compressed.  Compressed files extensions are as follows:

- dbd: dcd
- ebd: ecd
- mbd: mcd
- nbd: ncd
- sbd: scd
- tbd: tcd
- mlg: mcg
- nlg: ncg

For compressed files that are transmitted to shore via the dockserver application, decompression is handled automatically by the dockserver application. However, compressed files that are retreived directly from the flashcard need to be decompressed manaully. This can be done using:

    /home/glideradm/code/slocum/bin2ascii/decompress_dbds.sh

See:

    > decompress_dbds.sh -h

for complete documentation on usage.

__*IMPORTANT*__: using directory names with whitespaces are a horrible idea and will always cause issues with file operations. If the compressed files are located in directory names with spaces, you should do the following:

1. cd to the directory containing the compressed files
2. create a temporary directory, i.e.:

        > mkdir -m 775 /tmp/decompress
3. Decompress the files using the following:

        > /home/glideradm/code/slocum/bin2ascii/decompress_dbds.sh -o /tmp/decompress *.ncg
4. Move the decompressed files from the temporary directory to the source:

        > mv /tmp/decompressed/* . && rmdir /tmp/decompressed;

