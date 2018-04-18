#Python Module
The RFM69_Pi.py module is located at [this GitHub location](https://github.com/BitKnitting/RFM69_pi).
# What I want to do
I want to:
* Communicate between the Feather and the Raspberry Pi over RFM69.
* Write all code in Python.  
  
My goal is NOT to:
* Write a generic solution.  Rather the code works for the should_I_water experience.
# Challenges
The challenges I ran across included:
* could not find a great [pHAT](https://www.raspberrypi.org/blog/introducing-raspberry-pi-hats/).  Unlike Arduino shields, there are not a gazillion different pHATs for the Raspberry Pi.  I could not find one with the RFM69 chip.
*  Finding an RFM69 Python module that speaks the protocol of [the RadioHead library](https://github.com/hallard/RadioHead).  Adafruit's RFM69 CircuitPython module is based on the RadioHead library.  This has implications during initialization and handshakes when sending/receiving data over the RFM69 protocol.
# Solutions
* Built a prototype RFM69 pHAT using [Adafruit's RFM69CHW breakout board](https://www.adafruit.com/product/3070).
* Ported Adafruit's RFM69 CircuitPython module to the Raspberry Pi.  Note: I have only tested the features I needed for this project.



# SPI Issues
SPI issues I have come across while porting the Adafruit Circuit Python RFM69 library]:
* In order to see packets on my logic analyzer, the baud rate needs to be set lower than the default of 10MHz.  The Logic analyzer is able to capture at a max of ~ 5MHz.  So I'm thinking <= 2.5MHz.
* The guidance in the [_RFM69 tricks for young players video_](https://youtu.be/7ItrQ6Ow_4c?t=170) advised the baud rate must be at least 62.5KHz.


It is easiest to send/receive Internet traffic.  It is not so easy to send/receive RFM69 traffic.  I couldn't find a reasonable hat for the Pi, so I am exploring using an RFM69 915 MHz module [I bought on eBay.](https://www.ebay.com/itm/RFM69HW-RFM69CW-RFM69W-443Mhz-868Mhz-915Mhz-Wireless-Transceiver-Rfm12b-W/331976853568?hash=item4d4b5cc840:m:mA0YixY-WyExZBEEMyyt4yw)

# RFM69 Python Library
My plan is to use [Eric Trombly's RFM69 Python library](https://github.com/etrombly/RFM69).
*NOTE: TBD ON PYTHON VERSION...I MIGHT NOT BE USING ERIC'S LIBRARY...DOESN't SEEM COMPATIBLE WITH FEATHER'S*

## Prerequisites

* Python 2.x.  Python 2.x comes preinstalled.
* RPI.GPIO.  I ran pip install rpi.gpio.  The version that was installed: ```RPi.GPIO (0.6.3)```
* spidiv.  I have already installed spidiv when I was installing [Raspberry Pi support for SPI](https://github.com/BitKnitting/should_I_water/wiki/Installing-SPI).
## Can I Get Eric's Library Working?
### Hardware
Here's the RFM69CHW pin out from [the datasheet](https://cdn.sparkfun.com/datasheets/Wireless/General/RFM69HCW-V1.1.pdf):
![RFM69CHW pinout](https://github.com/BitKnitting/should_I_water/blob/master/images/RFM69CHW_pinout.png)  
I made a prototype board using [Adafruit's RFM69 (915MHz) BoB](https://www.adafruit.com/product/3070):  
![Adafriot's RFM69 BoB](https://cdn-learn.adafruit.com/assets/assets/000/031/722/small360/adafruit_products_pinouts.jpg)  
I used all pins on the bottom row except the EN pin.  
I mapped the pins based on [Eric's hardware setup](https://github.com/etrombly/RFM69) and the Raspberry Pi 3 model b pinout:

| RFM69 pin| Pi pin|
| :------- |:------| 
| 3v3      |17     |
| DIO0     |18     |
| MOSI     |19     |
| MISO     |21     |
| CLK      |23     |
| CS       |24     |
| GND      |25     | 
| RESET    |28     | 
  
![SPI pins on Raspberry Pi 3](http://robotics.hobbizine.com/pics/rdupi.png)  
Here is the pinout on the protoboard:  
![Protoboard pinout](https://github.com/BitKnitting/should_I_water/blob/master/images/pin_out_RFM69_protoboard.png)  
  
Finally, here is the prototype board I made:
![RFM69 prototypeboard](https://github.com/BitKnitting/should_I_water/blob/master/images/RFM89_Protoboard.jpg)
### Software
Port of Adafruit's RFM69 python library

## Pythonism
The library has two __init()__ functions.  Both use an asterisk as a parameter to pass in.:
* ```def __init__(self, address, *, offset=0, bits=1):```
* ```def __init__(self, spi, cs, reset, frequency, *, sync_word=b'\x2D\xD4',preamble_length=4, encryption_key=None, high_power=True, baudrate=10000000):```    
  
I had not seen an asterisk used as a parameter passed into a function.  According to [this Stackoverflow article](https://stackoverflow.com/questions/14301967/python-bare-asterisk-in-function-argument), this is a feature of Python 3...`* is used to force the caller to use named arguments`.  
What RTFM you say?  Apparently, this feature is covered in the [Python 3 documentation](https://docs.python.org/3/reference/compound_stmts.html#function-definitions).  Ugh.  I'm not smart enough to read this correctly...or it is not written for a person who comes from my context.  Thank you, Stackoverflow!
  
  
[Erik's RFM69 library](https://github.com/etrombly/RFM69) has two python libraries:
* [RFM89.py](https://github.com/etrombly/RFM69/blob/master/RFM69.py)
* [RFM69registers.py](https://github.com/etrombly/RFM69/blob/master/RFM69registers.py)  
I copied the libraries into the /usr/lib/python2.7 directory on the Raspberry Pi.
# Test
The test sends RFM69 packets between the Raspberry Pi and an RFM69CHW Feather.
* Using pin 28 gave the error: ```ValueError: 'The channel sent is invalid on a Raspberry Pi'```.  Switched to pin 22.


My plan is to follow [the RFM69 on Raspberry Pi outlined by Jeelabs](https://jeelabs.org/2015/05/20/rfm69-on-raspberry-pi/).

Because of the time it takes, I'll start with getting the hardware together.  The goal is to make the ["RasPi RF" add-on](https://github.com/jeelabs/embello/tree/master/projects/rpr).  This small board will plug into my new Raspberry Pi 3 Model B+. I will use [Jeelab's schematic](https://jeelabs.org/book/1521c/) as my starting point.  [This diagram](https://jeelabs.org/book/1521a/) helped me best understand Jeelab's pinout mapping from the RFM69CW to the Raspberry Pi 1:  
![Jeelab pinout](https://github.com/BitKnitting/should_I_water/blob/master/images/JeeLab_raspberrypi_pinoutpng.png)

Jeelab's schematic was based on [the Raspberry Pi 1 pinout](https://howto8165.wordpress.com/2014/08/15/raspberry-pi-pinout/):  
  
![Raspberry Pi 1 pinout](https://github.com/BitKnitting/should_I_water/blob/master/images/RasberryPi_1_pinout.png)

The Jeelab schematic uses the bottom 6 rows of the Raspberry Pi's header (pins 26 - pin 15).

The Raspberry Pi 3 model B+ has equivalent pinouts ( [image from this web page](http://pi4j.com/pins/model-b-plus.html) ):
![Raspberry Pi 3 Jeelab pinout](https://github.com/BitKnitting/should_I_water/blob/master/images/raspberrypi_3_pinout_for_jeelab.png)  
While I'm at it, this image does a great job showing the SPI pins relative to the Raspberry Pi PCB:
![SPI pins on Raspberry Pi 3](http://robotics.hobbizine.com/pics/rdupi.png)  
The GPIO pins are labeled differently.  I will be using Wiring Pi to talk to the RFM69's SPI from the Raspberry Pi.  I am pretty sure Wiring Pi hides the difference within a mapping layer.

# Installing SPI on the Raspberry Pi
I used the instructions within [this article](https://www.raspberrypi-spy.co.uk/2014/08/enabling-the-spi-interface-on-the-raspberry-pi/) to get SPI running and accessible through a Python library.
