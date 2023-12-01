glideradm cheatsheet providing quick links and info for working as glideradm to see active deployments and process data sets. The following information and utilities applies to the user __glideradm__.

# Contents
- [RU-COOL Glider Deployments Status Page](https://marine.rutgers.edu/cool/data/gliders/deployments/)
- [View deployments in the old coolops database](#view-coolops-deployments)
- [View deployments in the new sfmc database](#view-sfmc-deployments)

## View coolops deployments

We are working to eliminate the __coolops__ database which is currently __ONLY__ used to create the real-time and delayed-mode kmz files. A function is defined in __glideradm__'s .bash_profile that craetes a view of actively deployed gliders registered in this data base. To view the actively deployed gliders in this data base, type:

    > coolops_deployed

    +--------+------------+-----+-----------+------------+---------------------+----------+-------------------+-------------+-------------------------+----------+---------------------+-----------+
    | name   | name       | id  | config_id | project_id | start_date          | end_date | deployment_status | pi          | technician              | added_by | date_added          | region_id |
    +--------+------------+-----+-----------+------------+---------------------+----------+-------------------+-------------+-------------------------+----------+---------------------+-----------+
    | sylvia | MARACOOS   | 886 |       338 |         48 | 2023-09-11 14:09:00 | NULL     | deployed          | Gong        | NULL                    | lnazzaro | 2023-09-11 20:53:14 |         0 |
    | uvi_02 | Hurricanes | 909 |       427 |         73 | 2023-11-02 14:47:00 | NULL     | deployed          | Miles       | Waite, Aragon, Haldeman | lgarzio  | 2023-11-02 11:44:52 |         0 |
    | ru32   | NJDEP      | 912 |       375 |         37 | 2023-11-03 14:18:00 | NULL     | deployed          | Kohut       | NULL                    | lnazzaro | 2023-11-03 11:56:31 |         0 |
    | ru39   | NJDEP      | 915 |       401 |         37 | 2023-11-03 14:13:00 | NULL     | deployed          | Saba, Kohut | NULL                    | lnazzaro | 2023-11-03 11:57:27 |         0 |
    | um_242 | OTIC pH    | 920 |       383 |         68 | 2023-11-09 14:40:00 | NULL     | deployed          | Pettigrew   | Prescott                | lgarzio  | 2023-11-09 11:17:36 |         0 |
    | ru40   | MARACOOS   | 923 |       404 |         48 | 2023-11-15 16:12:00 | NULL     | deployed          | Saba        | Waite, Aragon, Haldeman | lgarzio  | 2023-11-15 13:45:22 |         0 |
    +--------+------------+-----+-----------+------------+---------------------+----------+-------------------+-------------+-------------------------+----------+---------------------+-----------+

## View sfmc Deployments

All file maintenance and glider data set processing, __EXCEPT kmz creation__ is controlled by the deployments registered in the __slocum_gpt__ data base. A function is defined in __glideradm__'s .bash_profile that craetes a view of actively deployed gliders registered in this data base. To view the actively deployed gliders in this data base, type:

    > sfmc_deployed

    +-------------+----------------------+---------------------+-------------------+-------+--------------+
    | glider_name | deployment_name      | deployed            | distance_flown_km | os    | project_name |
    +-------------+----------------------+---------------------+-------------------+-------+--------------+
    | ru39        | ru39-20231103T1413   | 2023-11-03 10:13:00 |           436.255 | 10.08 | RMI          |
    | ru40        | ru40-20231115T1612   | 2023-11-15 11:12:00 |           277.451 | 10.08 | RMI          |
    | um_242      | um_242-20231109T1440 | 2023-11-09 09:40:00 |           539.696 |  8.50 | NOAA OAP     |
    +-------------+----------------------+---------------------+-------------------+-------+--------------+

