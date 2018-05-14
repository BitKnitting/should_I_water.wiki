The prototype RFM69 pHAT connects [Adafruit's RFM69CHW breakout board](https://www.adafruit.com/product/3070) to a Raspberry Pi 3 model b.  
![actual rfm69 pHAT](https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/actual_proto_rfm69_pHAT.png)  
Note: I used a 3" wire for the antenna as noted in [Adafruit's learning guide](https://learn.adafruit.com/adafruit-rfm69hcw-and-rfm96-rfm95-rfm98-lora-packet-padio-breakouts/assembly#wire-antenna).
# Pin Mapping
The Adafruit RFM69 BoB pin <-> Raspberry Pi 3 model b header pins mapping I used:

| RFM69 BoB pin| Pi pin|
| :-------: |:------| 
| 3v3      |17     |
| DIO0     |18     |
| MOSI     |19     |
| MISO     |21     |
| CLK      |23     |
| CS       |24     |
| GND      |25     | 
| RESET    |22     |   
  
For reference, the Raspberry Pi 3 model b header:![Raspberry Pi 3 model b header](https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/Proto_RFM69_pi_BoB.png)  
  
Here's the RFM69CHW pin out from [the datasheet](https://cdn.sparkfun.com/datasheets/Wireless/General/RFM69HCW-V1.1.pdf):
![RFM69CHW pinout](https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/RFM69CHW_pinout.png)