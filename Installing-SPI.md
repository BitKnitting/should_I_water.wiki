The steps to get SPI up and running on a Raspberry Pi 3 model b include:
# Enable SPI
i.e.: ```$ sudo raspi-config```...then get into interfacing options.  Choose SPI and choose Yes to turn on the interface.
## Check
Check to see that the SPI drivers are running on the Raspberry Pi:
```
$ lsmod | grep spi
spidev                  7373  0
spi_bcm2835             7596  0  
  
$ ls /dev/spi*
/dev/spidev0.0  /dev/spidev0.1
```
## Loopback Test
Run the [loopback test](https://www.raspberrypi.org/documentation/hardware/raspberrypi/spi/README.md) To verify SPI is working through MISO/MOSI.  First, I put a wire between the MOSI and MISO pins:
![SPI pins on Raspberry Pi 3](http://robotics.hobbizine.com/pics/rdupi.png)
```
$ wget https://raw.githubusercontent.com/raspberrypi/linux/rpi-3.10.y/Documentation/spi/spidev_test.c
gcc -o spidev_test spidev_test.c
./spidev_test -D /dev/spidev0.0
spi mode: 0
bits per word: 8
max speed: 500000 Hz (500 KHz)

FF FF FF FF FF FF
40 00 00 00 00 95
FF FF FF FF FF FF
FF FF FF FF FF FF
FF FF FF FF FF FF
DE AD BE EF BA AD
F0 0D
```
# Slap on the Python Layer
I like to check what versions of Python are installed:
```
 $ ls -la /usr/bin/python*
lrwxrwxrwx 1 root root       9 Jan 24  2017 /usr/bin/python -> python2.7
lrwxrwxrwx 1 root root       9 Jan 24  2017 /usr/bin/python2 -> python2.7
-rwxr-xr-x 1 root root 3162224 Nov 24 17:33 /usr/bin/python2.7
lrwxrwxrwx 1 root root       9 Jan 20  2017 /usr/bin/python3 -> python3.5
-rwxr-xr-x 2 root root 3976264 Jan 19  2017 /usr/bin/python3.5
-rwxr-xr-x 2 root root 3976264 Jan 19  2017 /usr/bin/python3.5m
lrwxrwxrwx 1 root root      10 Jan 20  2017 /usr/bin/python3m -> python3.5m
```
Which tells me I have both version 2.x and 3.x installed.  All is good for now.
## Install python-spidev
To access SPI from Python, this library must be installed: ```$ sudo apt-get install python-spidev python3-spidev```
# NOTE: DON'T THINK I NEED!
## Install wrapper
To install the Python SPI Wrapper, I first need to install the python dev tools so that python.h is available:
``` $ sudo apt-get install python-dev python3-dev```.  As noted in [this Stack Overflow exchange](https://stackoverflow.com/questions/31002091/what-is-python-dev-package-used-for): 
[python-dev](https://docs.python.org/2/extending/extending.html) contains everything needed to compile python extension modules ().
### Install py-spidev
Finally it is time to install [py-spidev](https://github.com/doceme/py-spidev).  I used the directions found in [this article.](https://www.raspberrypi-spy.co.uk/2014/08/enabling-the-spi-interface-on-the-raspberry-pi/):
```
wget https://github.com/Gadgetoid/py-spidev/archive/master.zip
unzip master.zip
rm master.zip
cd py-spidev-master
sudo python setup.py install
```
# END OF DON'T THINK I NEED.
# Speaking SPI
* Import the module:   
```import spidev```
* initialize the interface:
```
        self._device = spidev.SpiDev()
        self._device.open(0, 0)
        self._device.max_speed_hz = baudrate
        self._device.mode = 0b00
```
baudrate is the value passed into the RFM69 class.  Mode:
```
Description: Property that gets / sets the SPI mode as two bit pattern of Clock Polarity and
Phase [CPOL|CPHA]
Range: 0b00 = 0 .. 0b11 = 3
```
The commands for sending/receiving data do not seem well documented to me.