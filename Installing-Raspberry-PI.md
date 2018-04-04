I install Raspberry Pi every once in a while.  Each time, I forget pieces of what I did to install the last time.   The goal here is to list the steps to follow when installing Raspbian Pi...at least the steps I recently used.  
* I got a [Raspberry Pi from Adafruit.](https://www.adafruit.com/product/1914)  I try to buy from Adafruit whenever I can because of their incredible learning tutorials and amazing support.  Adafruit is the kind of company I wish more companies were like.
* Get a micro SD card.  [This](https://smile.amazon.com/gp/product/B073JYVKNX/ref=oh_aui_detailpage_o03_s00?ie=UTF8&psc=1) is the one I am using.
* Format the SD card using SDFormatter(Overwrite).
* Download a Raspbian OS image.  I downloaded [Raspbian Stretch Light](https://www.raspberrypi.org/downloads/raspbian/).
* Burn the Rasbian OS image onto the SD card using [Etcher](https://etcher.io/).
* Open a Terminal window and check to see the SD card shows up:  ```$ ls \Volumes```.  You should see a boot volume.
  * Try removing and reinserting the SD card if it doesn't show up.
* I use ssh to communicate with the Raspberry Pi.  Get ssh to work by going to the boot drive: ```$ cd \Volumes\boot``` and creating an ssh file: ```$ touch ssh```.
  * You can verify the ssh file was created by: ```$ ls s*```.