# Resources
## Rectifiers
* [Afrotechmod's excellend YouTube video on rectifiers](https://www.youtube.com/watch?v=cyhzpFqXwdA)
* Background on the electronics behind a rectifier - [EEVBlog #490 Peak Detector Circuit](https://www.youtube.com/watch?v=jllsqRWhjGM&t=915s).  The rectifier's job is to take in AC and transform it into DC.  DC can then be fed into the DC-DC Buck converter.

# Hardware Components
The hardware components include:
## Plumbing
* a [Valve hose connector](https://amzn.to/2OpPRLv) - One of the connectors attaches to our gardening hose.  The other attaches to the Orbit Valve(s).  
* a [24V Orbit Valve](https://amzn.to/2LxMhBi) - You can get either male or female threaded.
* a [24V adapter](https://www.amazon.com/gp/product/B000VRYVYS/ref=oh_aui_search_detailpage?ie=UTF8&psc=1).
* Some type of enclosure.  I don't have any one set thing.  I keep going back and forth between some enclosure I 3D Print and some box I found around the house that (seems?) is empty.
## Digital
* an [Adafruit Feather M0 RFM69HCW-915 MHz](https://www.adafruit.com/product/3176) - The Feather listens for commands to start watering (which includes info on how many minutes).  When it gets a start watering command, it turns on the valve. 
* Stuff to power the Feather from the 24VAC adapter.
  * a [DC-DC Buck Converter](https://amzn.to/2LvuZVb) to take the ~33-40VDC (That happens after rectifying the 24VAC) down to 3.3VDC.
  * a rectifier circuit I put together (explained below).  That means some electronics parts and a prototype board.  If you DIY electronic circuits, you may have the stuff you need.  I'll list what I used later.
# Power
The valve will take in the 24VAC from the adapter.  But a 24VAC adapter will not supply power to a 3.3VDC Feather!  Yet, I want to consolidate to one power supply.  In order to do this, we need to convert the 24VAC to 3.3V DC.
<p align="center"><img src="https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/watering_puck_power.png" alt="text" width=600></p>   
  
## Convert 24VAC to 3.3VC
There are two components we will use:
* a DC-DC Buck converter.
* a rectifier.
### Smoothing the WAVE with a Rectifier
This image describes the difference our electronic devices "get" when they are either AC or DC:
<p align="center"><img src="http://2.bp.blogspot.com/-aFfzp0Ygf44/VmblquWSCgI/AAAAAAAAA4E/PxBiUqzmG98/s320/Capture2.JPG" alt="text" width=400></p>   
  
The 24VAC adapter comes into a device with those awesome peaks and valleys.  DC current comes in flat.  So the first step is to transform this wave into a flat line. 
#### Getting a Straight Line of Current
Step one is to set up a full-wave rectifier with four diodes.
<p align="center"><img src="https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/fullWaveRectifier.png" alt="text" width=400></p>    
  
#### Keeping the Current Straight
We need a capacitor to keep the current straight. So what size should it be?  Using the formula:
<p align="center"><img src="https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/formulaForCurrent.png" alt="text" width=400></p>    
   
* I = .035A.  From previous tests, I'm putting the amount of current used by the Feather as 35mA.  
* t = 1/120 Hz (full-wave) = .0083 s
* I'll use 1V for ripple.  I recall I saw this used in other similar DIY projects.  I'm not an expert and it has been awhile...but for now...
 
C = .035*.0083/1 = .0002905 = 291µF.

So we need a capacitory that is >= 291 µF.  We'll also need it to spec'd to handle >= 40V.  
Here are the parts I have on hand:  
<p align="center"><img src="https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/PartsOnHand.jpg" alt="text" width=400></p>   
  
Maybe not what I would use if I was going to a parts store, but good enough:
* 3 50V 100µF caps
* one prototype board
* 4 1N4007 diodes
* a terminal block I am cutting such that each end of the proto board has 2 wire connections

After soldering the diodes into a full-wave rectifier and attaching the capacitors in paralle



