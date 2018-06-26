# Python Module
The RFM69_Pi.py module is located at [this GitHub location](https://github.com/BitKnitting/should_I_water/blob/master/Rasp_Pi_2018/libs/RFM69_lib.py).  It is a port of [Tony DiCola's RFM69 Circuit Python library](https://github.com/adafruit/Adafruit_CircuitPython_RFM69) he wrote for Adafruit.  A HUGE THANK YOU TO TONY.
# What I want to do
I want to:
* Communicate between the Feather and the Raspberry Pi over RFM69.
* Write code in Python.  
  
My goal is NOT to:
* Write a generic solution.  Rather the code works for the should_I_water experience.
# Challenges
The challenges I ran across included:
* could not find a great [pHAT](https://github.com/BitKnitting/should_I_water/wiki/Prototype-RFM69-pHAT).  Unlike Arduino shields, there are not a gazillion different pHATs for the Raspberry Pi.  I could not find one with the RFM69 chip.
*  Finding an RFM69 Python module that speaks the protocol of [the RadioHead library](https://github.com/hallard/RadioHead).  Adafruit's RFM69 CircuitPython module is based on the RadioHead library.  This has implications during initialization and handshakes when sending/receiving data over the RFM69 protocol.
# Solutions
* Built a [prototype RFM69 pHAT](https://github.com/BitKnitting/should_I_water/wiki/Prototype-RFM69-pHAT) using [Adafruit's RFM69CHW breakout board](https://www.adafruit.com/product/3070).
* Ported Adafruit's RFM69 CircuitPython module to the Raspberry Pi.  Note: I have only tested the features I needed for this project.

