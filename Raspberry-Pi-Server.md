# Overview
The code is located at [this GitHub location](https://github.com/BitKnitting/should_I_water/tree/master/Rasp_Pi_2018).  
<img src="https://docs.google.com/drawings/d/e/2PACX-1vQLlHkIvyCipRv10yDzBrfiv2-_lzjo-qCs0Uorgx3bP5NRO499y628pDcKBhJgvQPq18TRDcD7Twtv/pub?w=960&amp;h=720">   
  
The Raspberry Pi server listens for [RFM69 packets](https://github.com/BitKnitting/should_I_water/wiki/RFM69-on-a-Raspberry-Pi) from a [moisture puck](https://github.com/BitKnitting/should_I_water/wiki/Moisture-Puck).  When a packet comes in and it is a moisture reading, the server stores the moisture reading into the database.  Using the 
