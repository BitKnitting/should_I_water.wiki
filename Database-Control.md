The [happyday-collect.service](https://github.com/BitKnitting/should_I_water/wiki/systemd-services) collects moisture readings from moisture pucks and stores them into the reading table of the garden_readings.db SQLite database.  
<p align="center" ><img src="https://docs.google.com/drawings/d/e/2PACX-1vS0qjWbADczDMLK9kJKcBoVH9oQdoXHHBO1wrkVpyJWRgeCVc0prIH5KaiZLoQdTITC6lSJjHXJvrLw/pub?w=500"></p>    
  
happyday-collect.service runs [collect_reading_tasks.py](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/should_i_water/collect_readings_task.py).  collect_readings_task.py relies on the [handle_moisture_packets_lib.py](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/libs/handle_moisture_packets_lib.py) module to collect and store moisture readings.  While storing the readings, the script checks to see if the reading is below the threshold set in the moisture_pucks table:
<p align="center"><img src="https://docs.google.com/drawings/d/e/2PACX-1vSkSNEMak_CMvkW_AJxkzAomsECxn77g4VuNCPuHfNVP-uK-GN82ut0uiXtq7SpkVC3j2R7rbaQHSQb/pub?w=282&amp;h=100"></p>  
This entry in the moisturepucks tables says the moisture puck whose node id = 1 has a description of "Strawberries".   The threshold value is 185.  The description identifies where the moisture puck is located. It can be any text string. It is used in the mail message.  With a threshold of 185, the last reading would tell should_i_water that it doesn't need to water because the reading of 220 > 185.   
  
The third table in the database is the valves table:

<img src="https://docs.google.com/drawings/d/e/2PACX-1vShxh6oRKV1Og3dfBjdc4oAHwfBkAzVWXR6EspvDZqHF0DogumpjezHx7TBf14L59XeDc4FSy5MBiUh/pub?w=844&amp;h=196">00">

