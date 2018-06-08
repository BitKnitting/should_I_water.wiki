The water puck uses a Feather with RFM69 to receive watering directions from the [Rasp Pi](https://github.com/BitKnitting/should_I_water/wiki/Raspberry-Pi-Server).  
<img src="https://docs.google.com/drawings/d/e/2PACX-1vSE6n1UaxYWPtDIyhhxWWyQqNFTnfEUvlyolKybNFFTfgVvE4AXKJYaBkge-2SeayMx7WUuz0lrf88y/pub?w=960&amp;h=720">  
There are three irrigation areas in my backyard.  Each area has tubing set up for drip irrigation.  Water flows from the outdoor spigot - which is letting the water through - to the valves.
<img src="https://docs.google.com/drawings/d/e/2PACX-1vTIbcKw2J-MWFXeqc-z7dXG0U_NE0oU-HRTVcHUV6CJGJjf0CH_7v_OFr1BpoP8A6NyzJc-XIH816WO/pub?w=881&amp;h=537">  
  
I am using [Orbit valves](https://smile.amazon.com/gp/product/B001H1NGOI/ref=smi_www_rco2_go_smi_1405964225?_encoding=UTF8&ie=UTF8&linkCode=sl1&linkId=9b083ece367fd955a6fcbd4f48b58f71&psc=1&tag=bitknittingwo-20).  The valves are turned On/Off by three relays controlled by a Feather. The Raspberry Pi sends a start/stop watering command for a specific valve over RFM69 to the Feather.   The Feather and the solenoids on the valves are powered with a 24VAC power supply ([more detail](https://github.com/BitKnitting/watering_puck/wiki/Power)).  
<img src="https://docs.google.com/drawings/d/e/2PACX-1vR7sp6JJA1aHvysCgn5ZTQ_WeWglseD-RLvRR9WfApvj0WuDo24eWvTp1gSmBCoo_WLnKShmTjpChC_/pub?w=960&amp;h=720">  



 

