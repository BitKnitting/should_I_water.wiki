
<center><img src="https://docs.google.com/drawings/d/e/2PACX-1vSLICmh9uR_3SFu_krcrWCe5AHRhU0Esla6MUpfaxHlxnEj4SthmrvgNiRCP1X3N6Xq6XVXjHv5bC_6/pub?w=697&amp;h=485"></center>
  
Here are images of a Moisture Puck:    
![Moisture Puck Enclosure](https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/moisture_puck_enclosure.png)
![moisture puck inside](https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/moisture_puck_inside.png)
# Hardware
The hardware includes a Feather RFM69HCW, an inexpensive moisture sensor, and an enclosure.  I tried making a robust enclosure on my 3D printer.  However, I was not able to make an enclosure that sufficiently withstood the sun and rain.  
# Firmware
The Arduino source code is located at [this GitHub location](https://github.com/BitKnitting/should_I_water/blob/master/MoisturePuck_2018/MoisturePuck_2018/MoisturePuck_2018.ino).  
<img src="https://docs.google.com/drawings/d/e/2PACX-1vS6zYysDk-sYO7mGuKIsptws-d8RmVcmiP8wN6_pZ2PlUClvMeY0OcPWRBIBXAJ_RsXSPefQpVNs1YX/pub?w=729&amp;h=635">  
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