During the summer, we grow a lot of herbs, fruits, and vegetables.  What we love about technology is how it can help us be EVEN LAZIER than we already are!  The goal of the should_I_water project is to notify us whether we need to water our plants.  In our current implementation, notification exists as a daily email message.  The email message tells us whether it recommends watering as well as the daily weather report.  The message includes the weather report to give us an idea if we have a chance of the skies providing the watering for us.  After all, we live in the Pacific Northwest.  Here, we are blessed with both an abundant amount of sunshine and rain.  In the future, a notification might go to our irrigation system.  This way, we don't have to get up off our chairs to grow our fruits and vegetables!
  
<img src="https://docs.google.com/drawings/d/e/2PACX-1vQmqHCtbkqFhFABcoyfG2BqFL9QIjvtPRCuZSvC7keuEeOD4YcfUY4kvYl-EhSo4_gr4XXDz8CK8nsQ/pub?w=408&amp;h=188"> 



Each planter (P1, P2, P3) has 5 Sensors (S1 through S5).  At 4AM, the sensors take moisture readings.  Each sensor sends the moisture reading to a Raspberry Pi server (server).  The server creates an email that contains an image similar to this:  
  
<img src="https://docs.google.com/drawings/d/e/2PACX-1vT48pdTBCHjfA4nnc-QNaXV0LPYUp5CCo06LkXSqV30Ado6FWuxzHetpZbKbjBr-CX0IIBIxKmLgume/pub?w=480&amp;h=360">
 
* Red dot: below the threshold for watering. 
* Green dot: above the threshold for watering.
  
TBD: The server's recommendation can get more informed by taking into account a prediction of rain.  For example, the server asks the weather API for weather information.  If there is a > 50% chance of rain, orange dots might replace the color of the red dots in email.


 


