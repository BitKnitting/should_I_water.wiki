The [happyday-collect.service](https://github.com/BitKnitting/should_I_water/wiki/systemd-services) collects moisture readings from moisture pucks and stores them into the reading table of the garden_readings.db SQLite database.  
<p align="center" ><img src="https://docs.google.com/drawings/d/e/2PACX-1vS0qjWbADczDMLK9kJKcBoVH9oQdoXHHBO1wrkVpyJWRgeCVc0prIH5KaiZLoQdTITC6lSJjHXJvrLw/pub?w=500"></p>    
  
happyday-collect.service runs [collect_reading_tasks.py](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/should_i_water/collect_readings_task.py).  collect_readings_task.py relies on the [handle_moisture_packets_lib.py](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/libs/handle_moisture_packets_lib.py) module to collect and store moisture readings.  While storing the readings, the script checks to see if the reading is below the threshold set in the moisture_pucks table:
<p align="center"><img src="https://docs.google.com/drawings/d/e/2PACX-1vSkSNEMak_CMvkW_AJxkzAomsECxn77g4VuNCPuHfNVP-uK-GN82ut0uiXtq7SpkVC3j2R7rbaQHSQb/pub?w=282&amp;h=100"></p>  
This entry in the moisturepucks tables says the moisture puck whose node id = 1 has a description of "Strawberries".   The threshold value is 185.  The description identifies where the moisture puck is located. It can be any text string. It is used in the mail message.  With a threshold of 185, the last reading would tell should_i_water that it doesn't need to water because the reading of 220 > 185.   
# Adding Watering Pucks
I made a watering puck for our front yard plants.  Adding a watering puck means we need to add a row to the valves table:    
  
<p align="center"><img src="https://docs.google.com/drawings/d/e/2PACX-1vTgcXY8Wjwf6eq3B5SPxW3chQYOT33DjeO06Z6NVjU0PsJHF8cRndY2kFpqa3dynDuBYwg54NQuGDGU/pub?w=600"></p>  

## Adding a Row
* Go into the folder that has the garden_readings.db.  On my Raspberry Pi, this is  ```$HOME/myLadybugHelper/databases```.  
* Open up the database: ```sqlite3 garden_readings.db```.
* (optional) Look at the contents of the valves table: ```select * from valves;```.
* Add a row for the watering puck.  Since this watering puck is at a different set of valves, it has a unique node ID.  I randomly choose 5 for the node ID. To add a row, we'll need to know the column names:   
  
```
sqlite> select sql from sqlite_master where type = 'table' and tbl_name='valves';
CREATE TABLE "valves" ("id" INTEGER NOT NULL PRIMARY KEY, "valveID" INTEGER NOT NULL, "moisturePuckID" INTEGER NOT NULL, "wateringPuckID" INTEGER NOT NULL, "description" VARCHAR(255) NOT NULL, "watering_time" INTEGER NOT NULL)
```

[A SQLite Insert Tutorial](http://www.sqlitetutorial.net/sqlite-insert/) provides us guidance on the SQLite command we'll use:  
  
```
INSERT INTO valves (valveID,moisturePuckID,wateringPuckID,description,watering_time) VALUES (103,2,5,'front yard',8);
```
Now our valves table looks like:  
  
```
sqlite> select * from valves;
1|102|1|4|Strawberries|8
2|101|1|4|Flowers near pond|8
3|103|2|5|front yard|8
```  
The internal method ```_water_if_needed(self,measurement)``` of the [handle_moisture_packets_lib.py](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/libs/handle_moisture_packets_lib.py) module uses the valves table to determine which valves to tell the watering puck responsible for the moisture pucks to turn on and for how many minutes. The valve ids are defined within the moisture puck's firmware.

  
