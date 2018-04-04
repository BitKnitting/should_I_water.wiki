# Installing SPI
Now that the Raspberry Pi is up and running with wifi, it's time to install SPI.  The steps include:
* Go into rasp configuration and enable SPI, i.e.: ```$ sudo raspi-config```...then get into interfacing options.  Choose SPI and choose Yes to turn on the interface.
  * Check to see that the SPI drivers are running on the Raspberry Pi:
```
$ lsmod | grep spi
spidev                  7373  0
spi_bcm2835             7596  0
```
## Installing the Python SPI Wrapper
I really like the latest version of Python, 3.6.  However, the RFM69 library must use 2.7.  The first thing to do is check what versions of Python are installed:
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
### Install python-spidev
To access SPI from Python, this library must be installed: ```$ sudo apt-get install python-spidev```
### Install python-dev
To install the Python SPI Wrapper, I first need to install the python dev tools so that python.h is available:
``` $ sudo apt-get install python-dev```.  As noted in [this Stack Overflow exchange](https://stackoverflow.com/questions/31002091/what-is-python-dev-package-used-for): 
[python-dev](https://docs.python.org/2/extending/extending.html) contains everything needed to compile python extension modules ().

Now that the API gunk needed to get to Python.h has been installed, it's time to install the spidev Python extension: 