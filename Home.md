During the summer, we grow a lot of herbs, fruits, and vegetables.  Thanks to the wonders of technology, we can be EVEN LAZIER than we already are when it comes to watering!  The goal of the should_I_water project is to notify us whether we need to water our plants.  In our current implementation, notification exists as a daily email message sent to me and my husband.  The email message tells us whether it recommends watering as well as the daily weather report.   

Here is an example email:  
***
Good Morning, Margaret!  
    
Partly cloudy until this afternoon.  
  
Planters up front - Unless the weather says otherwise, you should water. The reading is 160, the threshold is 180, the battery level is 3.77.

I put together more detailed weather info below.   You can click on the iddy-biddy image to make it bigger.

Please find many things to smile about.

With love,
Thor's little helper  
![Daily Weather](https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/daily_weather.png)


The message I send to my husband is similar but doesn't include details about the moisture reading and threshold I set:
***
Good Morning, Thor!


Planters up front - Unless the weather says otherwise, you should water.

Clear throughout the day.

I put together more detailed weather info.  You can click on the iddy-biddy image to make it bigger.

Please find many things to smile about.

With love,
Thor's little helper
***
The image below gives a high-level overview of the email:
<img src="https://docs.google.com/drawings/d/e/2PACX-1vTcqKWz0rjP_o_c2vz3dvcCUpGYfLg5SBWiG4BVq5IpfjdAQTJD9cV66DvwDB49NSuhAvWslo5SPRGT/pub?w=952&amp;h=326">  
I have put a [moisture puck](https://github.com/BitKnitting/should_I_water/wiki/Moisture-Puck) in one of the planters that are at the front of our house.  At 4AM, the RFM69CHW Feather wakes up and reads the moisture sensor.  After reading the moisture sensor, the Feather sends the reading over [RFM69](https://github.com/BitKnitting/should_I_water/wiki/RFM69-on-a-Raspberry-Pi) to a [Raspberry Pi](https://github.com/BitKnitting/should_I_water/wiki/Raspberry-Pi-Server).  The Raspberry Pi stores the reading in a database.  At 5AM, a service on the Raspberry Pi wakes up and [sends an email message](https://github.com/BitKnitting/should_I_water/wiki/Send-email) to my gmail.com email and one to my husband, who uses outlook.com.
  


 


