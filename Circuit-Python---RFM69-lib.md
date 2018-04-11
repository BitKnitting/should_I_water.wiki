As I write this, [the latest version of CircuitPython is 2.2.4](https://github.com/adafruit/circuitpython/releases/tag/2.2.4). 
# Install CircuitPython 
* copy [adafruit-circuitpython-feather_m0_rfm69-2.2.4.bin](https://github.com/adafruit/circuitpython/releases/download/2.2.4/adafruit-circuitpython-feather_m0_rfm69-2.2.4.bin) to my local drive.
* Double click on the Feather's reset button to put the Feather into bootloader mode.
* Use [BOSSA](https://github.com/shumatech/BOSSA) to install Circuit Python onto the Feather (choosing the option to erase all files).
* Click the reset button on the Feather to switch the Feather from bootloader to running mode.
* Minimize the amount of space taken by files.  From a Terminal window:
```
mdutil -i off /Volumes/CIRCUITPY
cd /Volumes/CIRCUITPY
rm -rf .{,_.}{fseventsd,Spotlight-V*,Trashes}
mkdir .fseventsd
touch .fseventsd/no_log .metadata_never_index .Trashes
```
# Test
The test is between the Raspberry Pi and the Feather.  The Raspbery Pi's code is located....
