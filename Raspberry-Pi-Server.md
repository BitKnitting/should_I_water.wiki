# Overview
The code is located at [this GitHub location](https://github.com/BitKnitting/should_I_water/tree/master/Rasp_Pi_2018).  
<img src="https://docs.google.com/drawings/d/e/2PACX-1vQLlHkIvyCipRv10yDzBrfiv2-_lzjo-qCs0Uorgx3bP5NRO499y628pDcKBhJgvQPq18TRDcD7Twtv/pub?w=960&amp;h=720">   
## Collect Moisture Readings  
When the Raspberry Pi boots up, the [happyday-collect.service](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/should_i_water/happyday-collect.service) starts running.  This systemd service runs [collect_readings_task.py](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/should_i_water/collect_readings_task.py). This python script listens for  [RFM69 packets](https://github.com/BitKnitting/should_I_water/wiki/RFM69-on-a-Raspberry-Pi) from a [moisture puck](https://github.com/BitKnitting/should_I_water/wiki/Moisture-Puck).  When a packet comes in and it is a moisture reading, the server stores the moisture reading into the database.  The moisture puck starts out by getting the current time and the time to wake up and take a reading by sending a TimeInfo packet.  Events that help debug are logged in the should_i_water.log file.
## Send email
Every morning at 5AM, systemd fires [happyday-email.timer](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/should_i_water/happyday-email.timer).  Happyday-email.timer starts up [happyday-email.service](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/should_i_water/happyday-email.service). 
### Environment Variables
Before running [send_mail_task.py](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/should_i_water/send_mail_task.py), systemd loads the environment variables listed in environment_siw.  environment_siw is not included in the build because it sets environment variables that contain sensitive information or path information specific to this build.  environment_siw contains the following environment variables:   
```
OUTLOOK_USERNAME=you@outlook.com
OUTLOOK_PASSWORD=thepasswordforyou@outlook.com
CLIENT_SECRET_FILE=/home/pi/somedir/client_secret.json
GMAIL_STORAGE=/home/pi/somedir/gmail.storage
DATABASE_FILE=/home/pi/somedir/databases/garden_readings.db
WEATHER_URL=https://api.darksky.net/forecast/<your secret key>/47.649093,-122.199153
WEATHER_PNG=/home/pi/somedir/weather_images/daily_weather.png
LOGFILE=/home/pi/somedir/should_i_water/should_i_water.log
```
The environment variables are then used within a python script.  For example, ```OUTLOOK_USERNAME = os.environ.get("OUTLOOK_USERNAME")```
### Building the Email Message
The email message is formatted as a multipart MIME.  One part is text.  The text message is created by calling the```build_message()``` function of the ```BuildMessage``` class.  There text can be either summary (i.e.: the second parameter to ```build_message() is True) or detailed (the second parameter is False).  The [Home page](https://github.com/BitKnitting/should_I_water/wiki) of this wiki shows an example of a detailed message.  The detailed message contains info about the specific moisture reading and what the threshold value to determine whether the soil should be watered.  The threshold for a moisture puck can be set in the database.  I use [Sqlite commands](https://github.com/BitKnitting/should_I_water/wiki/Moisture-Puck#node) to add threshold information for a node.  The summary message does not include details of moisture puck readings.  That suits my husband just fine.
### Building the Weather Image