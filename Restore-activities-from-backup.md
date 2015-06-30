##Shit happens ....##

Suppose you have some cron backup scheme on your activities server and want to dig some older version of an activity from a Mongo backup. The following is the backbone of one of our admin tools (adminbackup):


`sudo su`

`cd /home/backup/DB_SAVE_ZIP/home/backup/DB_SAVE/DB_SAVE_2014-11-14t07_00/lxxl`

`tar -zxvf DB_SAVE_2014-11-14t07_00.tar.gz`

`touch activities.json`

`exec bsondump activities.bson > activities.json`

`grep "53fdb36a3361eb3a376f04ca" activities.json`

