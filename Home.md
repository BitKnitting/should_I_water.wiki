During the summer, we grow a lot of herbs, fruits, and vegetables.  Thanks to the wonders of technology, we can be EVEN LAZIER than we already are when it comes to watering!  Using our handy-dandy "should-i-water" experience, our plants can be automatically watered by using the handy-dandy water and moisture pucks.  Additionally, we can choose to get a daily report delivered to our email address.  
    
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


[Moisture pucks](https://github.com/BitKnitting/should_I_water/wiki/Moisture-Puck) are put in each watering zone.  in one of the planters that are at the front of our house.  At 4AM, the RFM69CHW Feather wakes up and reads the moisture sensor.  After reading the moisture sensor, the Feather sends the reading over [RFM69](https://github.com/BitKnitting/should_I_water/wiki/RFM69-on-a-Raspberry-Pi) to a [Raspberry Pi](https://github.com/BitKnitting/should_I_water/wiki/Raspberry-Pi-Server).  The Raspberry Pi stores the reading in a database.  At 5AM, a service on the Raspberry Pi wakes up and [sends an email message](https://github.com/BitKnitting/should_I_water/wiki/Send-email) to my gmail.com email and one to my husband, who uses outlook.com.  
<img src="https://docs.google.com/drawings/d/e/2PACX-1vTOUbj5_cMzQh_ef-JvZFi6wVNJvBbUqVCy2iZ7hb3Of4HmKz5TCOqfhtbRfLnLBSu0BpOo79LTcC8h/pub?w=960&amp;h=720">

  


 


