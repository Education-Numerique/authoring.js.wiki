Shit happens ....

Suppose you have some backup scheme and want to dig some older version in Mongo. Education & Numérique keeps some backups of the database, just in case.

`sudo su`

`cd /home/backup/DB_SAVE_ZIP/home/backup/DB_SAVE/DB_SAVE_2014-11-14t07_00/lxxl`

`tar -zxvf DB_SAVE_2014-11-14t07_00.tar.gz`

`touch activities.json`

`exec bsondump activities.bson > activities.json`

`grep "N\ Petit.*aster" activities.json > toto.json`
