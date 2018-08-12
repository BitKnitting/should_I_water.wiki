The valves are powered by 24VAC.  We will use this power supply to run our 3.3VDC Feather.

We go from 24VAC to 3.3VDC in two steps:
* Smooth AC to DC using a Full-Wave Bridge Rectifier.
* Step voltage down from 24V to 3.3V using a DC-DC Buck Converter.
### Rectifier

__Parts Used:__
* 1 50V 330µF cap
* 1 prototype board
* 4 1N4007 diodes  
To calculate the size of the capacitor, we use the formula:
<p align="center"><img src="https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/formulaForCurrent.png" alt="text" width=400></p>    
   
* I = .035A.  From previous tests, I'm putting the amount of current used by the Feather as 35mA.  
* t = 1/120 Hz (full-wave) = .0083 s
* I'll use 1V for ripple.  I recall I saw this used in other similar DIY projects.  I'm not an expert and it has been awhile...but for now...



# Resources
## Rectifiers
* [Afrotechmod's excellent YouTube video on rectifiers](https://www.youtube.com/watch?v=cyhzpFqXwdA)
* [Awesome Instructable building a Full Wave Rectifier](https://www.instructables.com/id/Make-A-Bridge-Rectifier-From-Diodes/) by Bits4Bots.
* Background on the electronics behind a rectifier - [EEVBlog #490 Peak Detector Circuit](https://www.youtube.com/watch?v=jllsqRWhjGM&t=915s).  The rectifier's job is to take in AC and transform it into DC.  DC can then be fed into the DC-DC Buck converter.
# Overview
The diagram below shows the ins-and-outs of the components that go into:
* a 24VAC providing power to 3.3VDC components.
* a relay switch to control turning the water valve on/off through software:      
<p align="center"><img src="https://docs.google.com/drawings/d/e/2PACX-1vTT3kYPfvVSVrtEu7ySXBAidllYblvpGTP1wkWt59H8fsGXaR2BBWdwVW6uKTFjouyfKT6sD-v9ccxp/pub?w=889&h=457" alt="text" width=500></p> 


# Hardware Components
The hardware components include:
## Plumbing
* a [Valve hose connector](https://amzn.to/2OpPRLv) - One of the connectors attaches to our gardening hose.  The other attaches to the Orbit Valve(s).  
* a [24V Orbit Valve](https://amzn.to/2LxMhBi) - You can get either male or female threaded.
* a [24V adapter](https://www.amazon.com/gp/product/B000VRYVYS/ref=oh_aui_search_detailpage?ie=UTF8&psc=1).
* Some type of enclosure.  I don't have any one set thing.  I keep going back and forth between some enclosure I 3D Print and some box I found around the house that (seems?) is empty.
## Power To The Feather (3.3VDC)   
<p align="center"><img src="https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/watering_puck_power.png" alt="text" width=600></p>   
  
The full-wave rectifier we'll be building is the one in [the DIY Full Wave (Bridge) Rectifier Project Youtube video](https://www.youtube.com/watch?v=xz2CopIS4e8).  Here's what it looks like:
<p align="center"><img src="https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/DIY_Full_Wave_Rectifier.png" alt="text" width=400></p> 
There are two components we will use:
* 1 50V 330µF cap
* 1 prototype board
* 4 1N4007 diodes
Note: To determine the

### Rectifier
A rectifier converts AC to DC Voltage.
<p align="center"><img src="http://2.bp.blogspot.com/-aFfzp0Ygf44/VmblquWSCgI/AAAAAAAAA4E/PxBiUqzmG98/s320/Capture2.JPG" alt="text" width=400></p>   
  
The 24VAC adapter comes into a device with those awesome AC peaks and valleys.  DC current comes in flat.  The first step is to transform these +/- peaks into a flat line. 
#### Step 1 - Flat Line
We start by setting up a __full-wave bridge__  rectifier with four diodes.
<p align="center"><img src="https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/fullWaveRectifier.png" alt="text" width=400></p>   
  
[The Instructable about building a Full Wave Rectifier](https://www.instructables.com/id/Make-A-Bridge-Rectifier-From-Diodes/) by Bits4Bots makes putting together a full-wave rectifier easy peasy. 

We add in a capacitor to keep the voltage at a constant value when a load is added to the circuit. But what size should it be?  Using the formula:
<p align="center"><img src="https://github.com/BitKnitting/should_I_water/blob/master/Misc/images/formulaForCurrent.png" alt="text" width=400></p>    
   
* I = .035A.  From previous tests, I'm putting the amount of current used by the Feather as 35mA.  
* t = 1/120 Hz (full-wave) = .0083 s
* I'll use 1V for ripple.  I recall I saw this used in other similar DIY projects.  I'm not an expert and it has been awhile...but for now...
 
C = .035*.0083/1 = .0002905 = 291µF.

So we need a capacitory that is >= 291 µF.  We'll also need it to spec'd to handle >= 40V.   
  

#### Step 2: 3.3VDC
The Feather is powered by a 3.3V power source.  Now that we have a constant voltage, we need to turn it down to 3.3V.  We'll do this with a DC-DC Buck Regulator.  I am using A [Drok DC-DC Buck Converter](https://amzn.to/2vx0lAN).  
## Switch
At the request of a level change of a GPIO pin on the Feather, the relay turns on/off the 24VAC.  When the 24VAC power is on, the valve is opened and irrigation begins.








