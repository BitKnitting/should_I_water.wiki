Now that the Raspberry Pi is up and running with wifi, it's time to install SPI.  The steps include:
* Go into rasp configuration and enable SPI, i.e.: ```$ sudo raspi-config```...then get into interfacing options.  Choose SPI and choose Yes to turn on the interface.
  * Check to see that the SPI drivers are running on the Raspberry Pi:
```
$ lsmod | grep spi
spidev                  7373  0
spi_bcm2835             7596  0
```