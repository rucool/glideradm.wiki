> [Wiki](https://github.com/rucool/glideradm/wiki) ▸ **Deployment Archiving**

Information on archiving recovered deployments.

# Contents
1. [Writing Archived Deployment KMZs](#writing-archived-deployment-kmzs)

## Writing Archived Deployment KMZs

Once recovered, 4 kmz files must be created and posted to a web endpoint:
1. Non-timestamped Track KMZ
2. Timestamped Track KMZ
3. Non-timestamped Track with Currents KMZ
4. Timestamped Track with Currents KMZ

The files are created using:

    /home/glideradm/code/archiving/old_db/write_coolops_deployment_kmzs.sh

and written to the deployment directory under:

    /home/coolgroup/slocum/deployments/YYYY/GLIDER-YYYYmmddTHHMM

One or more coolops (old database) deployment ids must be specified as an input to write_coolops_deployment_kmzs.sh. This can be done by querying the coolops MySQL database for the deployment(s) of interest.

Once written, the kmz files are automatically sync'd to the corresponding web end point via an every 15 minutes cronjob and are then accessible from the [deployments status web page](https://marine.rutgers.edu/cool/data/gliders/deployments/).



