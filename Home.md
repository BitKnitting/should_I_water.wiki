The goal of the should_I_water project is to give us an early morning recommendation on what needs watering in our planters:

<img src="https://docs.google.com/drawings/d/e/2PACX-1vT48pdTBCHjfA4nnc-QNaXV0LPYUp5CCo06LkXSqV30Ado6FWuxzHetpZbKbjBr-CX0IIBIxKmLgume/pub?w=480&amp;h=360">

Each planter (P1, P2, P3) has 5 Sensors (S1 through S5).  At 4AM, the sensors take moisture readings.  Each sensor sends the moisture reading to a Raspberry Pi server (server).  The server creates an email with a map of the three planters similar to the map above.  If the reading is:
* below the threshold for watering, a red dot 
* above the threshold for watering, a green dot
is placed at the sensor location.  
  
TBD: The server's recommendation can get more informed by taking into account a prediction of rain.  For example, the server asks the weather API for weather information.  If there is a > 50% chance of rain, orange dots might replace the color of the red dots in email.


 


