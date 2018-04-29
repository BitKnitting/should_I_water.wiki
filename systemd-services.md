I used systemd to manage the services running on the Raspberry Pi.  Being new to systemd, I found the following info useful to figure out how to get systemd to do what I want:
* [Intro to systemd video](https://youtu.be/AtEqbYTLHfs?t=147).  
  * [Place in the video where using commands starts](https://youtu.be/AtEqbYTLHfs?t=230).
* [systemd in Raspberry Pi documentation](https://www.raspberrypi.org/documentation/linux/usage/systemd.md)
* [Article on how to autorun service using systemd](https://www.raspberrypi-spy.co.uk/2015/10/how-to-autorun-a-python-script-on-boot-using-systemd/).
# Location of systemd service files
systemd service files are located at ```/lib/systemd/system```.  Once I created my .service file, I copied it there and tried out some of the commands.
# Useful Commands
I found the following commands the most useful as I was working with systemd.  I executed them from within a ssh connection to my Raspberry Pi:
* To make sure systemd can execute the script, be sure to ```sudo chmod +x {python script}```
* ```systemctl list-units | grep .service``` - lists all the current services running.  I like to get a bigger picture on what's running on my Raspberry Pi.
* ```systemctl status happyday-collect.service```- checks the status of a service.
* ```journalctl _PID=561``` - where the process ID will vary based on the system status.  This command is useful when my service failed to start (i.e.: checked this with ```systemctl status ...```) and got back a failed state, e.g.:
```
 $ systemctl status happyday-collect.service
happyday-collect.service - Collect moisture readings.
   Loaded: loaded (/lib/systemd/system/happyday-collect.service; enabled; systemvendor preset: enabled)
   Active: failed (Result: exit-code) since Wed 2018-04-25 10:52:43 PDT; 49s ago
  Process: 561 ExecStart=/usr/bin/python3 /home/pi/RFM69_Pi/rcv_store_measurements.py (code=exited, status=1/FAILURE)
 Main PID: 561 (code=exited, status=1/FAILURE)
```
The status feedback tells me this service is enabled (i.e.: it will start when the system boots).  However, the service couldn't be started.  The process ID is 561...

* ```journalctl -u happyday-collect.service --since today``` - check for errors or other messages related to systemd's running of a service.  (Note: see [this post on systemd journaling](https://www.digitalocean.com/community/tutorials/how-to-use-journalctl-to-view-and-manipulate-systemd-logs).
* ```sudo systemctl disable happyday-collect.service``` - use disable or enable to change whether the service starts when the system boots.  ```sudo``` is used when changing / manipulating services.
* ```sudo systemctl stop happyday-collect.service``` - use stop or start to stop/start the service.


# Autorun
```  
pi@greenie:~ $ systemctl list-units | grep biggest
biggestgreenie_flask.service                                                 loaded active running   The Biggest FLASK Greenie Service                                                        
biggestgreenie_pagekite.service                                                                 loaded active running   The Biggest Greenie PAGEKITE Service 
```
* [biggestgreenie_flask.service](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/blob/master/systemd%20files/biggestgreenie_flask.service) 
* [biggestgreenie_pagekite.service](https://github.com/BitKnitting/HappyDay_BiggestGreenie_web_server/blob/master/systemd%20files/biggestgreenie_pagekite.service)  
  
It is useful to look at the log files when the services doesn't act as expected.  In this example, we got 404's when trying to access the game.html and about.html pages.
```
 $ systemctl status biggestgreenie_flask.service
● biggestgreenie_flask.service - The Biggest FLASK Greenie Service
   Loaded: loaded (/lib/systemd/system/biggestgreenie_flask.service; enabled; vendor preset: enabled)
   Active: active (running) since Sun 2018-03-11 04:51:52 PDT; 2h 22min ago
 Main PID: 460 (python3)
   CGroup: /system.slice/biggestgreenie_flask.service
           ├─460 /usr/bin/python3 /home/pi/web_server/BiggestGreenie.py
           └─490 /usr/bin/python3 /home/pi/web_server/BiggestGreenie.py

Mar 11 06:36:38 greenie python3[460]:     self.emit(record)
Mar 11 06:36:38 greenie python3[460]:   File "/home/pi/.local/lib/python3.5/site-packages/flask/logging.py", line 68, in emit
Mar 11 06:36:38 greenie python3[460]:     StreamHandler.emit(self, record)
Mar 11 06:36:38 greenie python3[460]: Message: 'power values: {}'
Mar 11 06:36:39 greenie python3[460]: Arguments: ([182.82022471910113, 473.79775280898878, 944.39325842696633, 761.39325842696633, 69
Mar 11 06:36:39 greenie python3[460]: 127.0.0.1 - - [11/Mar/2018 06:36:38] "POST /getData HTTP/1.1" 200 -
Mar 11 06:36:41 greenie python3[460]: 127.0.0.1 - - [11/Mar/2018 06:36:41] "GET / HTTP/1.1" 200 -
Mar 11 06:36:50 greenie python3[460]: 127.0.0.1 - - [11/Mar/2018 06:36:50] "GET /game.html HTTP/1.1" 404 -
Mar 11 06:37:17 greenie python3[460]: 127.0.0.1 - - [11/Mar/2018 06:37:17] "GET /about.html HTTP/1.1" 404 -
```
# Manually Running