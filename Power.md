Both the Feather and the solenoids on the Valve start with a 24VAC power source. A 24VAC power source is standard for the Orbit solenoid controlled valves that I am using.  
<img src="https://docs.google.com/drawings/d/e/2PACX-1vTIbcKw2J-MWFXeqc-z7dXG0U_NE0oU-HRTVcHUV6CJGJjf0CH_7v_OFr1BpoP8A6NyzJc-XIH816WO/pub?w=881&amp;h=537">  
# Power To The Feather
The 24VAC needs to be transformed into 3.3VDC to power the Feather.  The steps I take to do this include:    
<img src="https://docs.google.com/drawings/d/e/2PACX-1vQ7hmVi0XWMmyWDAJvs-ZohaDWOF_XzHLWUYwaomrLy2KkOSVD4TQ6dKvlUdUNlI5vJuRmbdB7l32ho/pub?w=893&amp;h=375">  
* The 24VAC power supply is fed into a full wave rectifier I made.  Note: I REALLY liked [Afrotech's YouTube explanation of rectifiers](https://www.youtube.com/watch?v=cyhzpFqXwdA).  The rectified signal is about 33VDC.  To get to 33V, I took 24VAC as the Vrms and then found Vmax - which is about 33V.
* The rectified signal is fed into a [Buck regulator I purchased from Amazon](https://amzn.to/2IDadOb).  The output is a clean 3.3VDC signal fed into power the Feather RFM69.
## Wiring
I used this diagram to wire up the components:
<img src="https://docs.google.com/drawings/d/e/2PACX-1vTxR3V5OxZoCGhz3nxNP-ifupHFgfSk2xYr-k3_brSFVvR3SZQ8J28z7lGH9he_EOHlV1_MoLYLefeY/pub?w=889&amp;h=457">