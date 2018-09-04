This year's evolution of my irrigation system has come to an end.  The goal of this post is to give a status report that is detailed enough to be used to improve on the project next summer.
# Irrigation Zones
There are three irrigation zones.  We can see these by looking at the valves table in the garden_readings.db on the Raspberry Pi.  
```
pi@raspberrypi:~/myLadybugHelper/databases $ sqlite3 garden_readings.db
SQLite version 3.16.2 2017-01-06 16:32:41
Enter ".help" for usage hints.
sqlite> select * from valves;
1|102|1|4|Strawberries|8
2|101|1|4|Flowers near pond|8
3|103|2|5|front yard|8
sqlite> select sql from sqlite_master where type = 'table' and tbl_name='valves';
CREATE TABLE "valves" ("id" INTEGER NOT NULL PRIMARY KEY, "valveID" INTEGER NOT NULL, "moisturePuckID" INTEGER NOT NULL, "wateringPuckID" INTEGER NOT NULL, "description" VARCHAR(255) NOT NULL, "watering_time" INTEGER NOT NULL)
```
There is a valve for each watering zone.  For example, 103 turns water on/off for the front planters.  There are two moisture pucks (ID 1 in the back, ID 2 is not used).  There are two watering pucks (id 4 in the back and id 5 in the front).
