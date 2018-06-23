
<center><img src="https://docs.google.com/drawings/d/e/2PACX-1vSLICmh9uR_3SFu_krcrWCe5AHRhU0Esla6MUpfaxHlxnEj4SthmrvgNiRCP1X3N6Xq6XVXjHv5bC_6/pub?w=697&amp;h=485"></center>
  
Here are images of a Moisture Puck:    
![Moisture Puck Enclosure](https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/moisture_puck_enclosure.png)
![moisture puck inside](https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/moisture_puck_inside.png)
# Hardware
The hardware includes a Feather RFM69HCW, an inexpensive moisture sensor, and an enclosure.  I tried making a robust enclosure on my 3D printer.  However, I was not able to make an enclosure that sufficiently withstood the sun and rain.  
**UPDATE NOTE: After watching Andreas Spiess' video, [_"Why most Arduino Soil Moisture Sensors suck"_](https://www.youtube.com/watch?v=udmJyncDvw0), I ordered some capacitive touch moisture sensors.  I am currently using the first type of moisture sensor Andreas discusses.**
# Firmware
The Arduino source code is located at [this GitHub location](https://github.com/BitKnitting/should_I_water/blob/master/MoisturePuck_2018/MoisturePuck_2018/MoisturePuck_2018.ino).  Here is a generalized view of the code flow:
<img src="https://docs.google.com/drawings/d/e/2PACX-1vS6zYysDk-sYO7mGuKIsptws-d8RmVcmiP8wN6_pZ2PlUClvMeY0OcPWRBIBXAJ_RsXSPefQpVNs1YX/pub?w=729&amp;h=635">  
## Node
Eventually, I will have moisture pucks at several locations within my front and back yard.  This way, I can water only as needed.  To do this, I identify each moisture puck with a node ID.  Nodes are defined in [reading_model.py](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/should_i_water/reading_model.py):
```
class Node(BaseModel):
    nodeID = IntegerField()
    description = CharField(max_length=255)
    threshold = IntegerField()
```
I use the following commands on the Raspberry Pi to see what is in the node table and add a node to the [garden_readings.db](https://github.com/BitKnitting/should_I_water/tree/master/Rasp_Pi_2018/databases):
```
$ sqlite3 garden_readings.db
sqlite> select * from node;
1|1|Planters up front|180
sqlite>update node set threshold=190 where id=2
```

## Input Pin
Note:  
``` int current_reading = analogRead(A0);  // !!!The moisture sensor must be on this analog pin.!!!```
  

## RTC - CircuitPython's Nemesis 
I wanted to use CircuitPython.  Not having the ability to wake up the M0 stopped me....sadly...i.e. I could not do this:
```
/********************************************************
  set_rtc
  see https://www.arduino.cc/en/Reference/RTC
********************************************************/
void set_rtc() {
  rtc.setTime(timeInfo.values.hour, timeInfo.values.minute, timeInfo.values.second);
  rtc.setAlarmTime(timeInfo.values.wateringHour, 00, 00);
  rtc.enableAlarm(rtc.MATCH_HHMMSS);
}
/********************************************************
  go_to_sleep
********************************************************/
void go_to_sleep() {
  rf69.sleep();
  rtc.standbyMode();
}
/********************************************************
  wake_up - called back by rtc when an alarm goes off.
********************************************************/
void wake_up() {
}
```