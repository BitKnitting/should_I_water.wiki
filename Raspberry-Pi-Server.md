The Raspberry Pi server:  
* reads the RFM69 915MHz packets from the sensors.  
  
<img src="https://docs.google.com/drawings/d/e/2PACX-1vSyHjgRAIM6JhIRp1gxDdo0zCs9Vng4dA7oW2Gc5n8x_oA-vI34YPsleoHHp4T82PMMjBIah0mVrzFN/pub?w=268&amp;h=233">  

* update sensor readings to include local weather info (use Wunderground).
  
* sends email to us with green, red, orange dots on each sensor location depending on the moisture + weather prediction for the day.