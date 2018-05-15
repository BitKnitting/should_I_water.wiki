# Overview
The code is located at [this GitHub location](https://github.com/BitKnitting/should_I_water/tree/master/Rasp_Pi_2018).  
<img src="https://docs.google.com/drawings/d/e/2PACX-1vQLlHkIvyCipRv10yDzBrfiv2-_lzjo-qCs0Uorgx3bP5NRO499y628pDcKBhJgvQPq18TRDcD7Twtv/pub?w=960&amp;h=720">   
  
When the Raspberry Pi boots up, the [happyday-collect.service](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/should_i_water/happyday-collect.service) starts running.  This systemd service runs [collect_readings_task.py](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/should_i_water/collect_readings_task.py). This python script listens for  [RFM69 packets](https://github.com/BitKnitting/should_I_water/wiki/RFM69-on-a-Raspberry-Pi) from a [moisture puck](https://github.com/BitKnitting/should_I_water/wiki/Moisture-Puck).  When a packet comes in and it is a moisture reading, the server stores the moisture reading into the database.  Using the 
