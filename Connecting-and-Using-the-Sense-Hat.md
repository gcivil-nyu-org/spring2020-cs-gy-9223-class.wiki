# Connecting and Using the Sense Hat

## Connecting Sense Hat to Raspberry Pi
Connecting the Sense Hat to a Raspberry Pi is very straightforward: power off the Pi and simply connect the 40-pin connector on the bottom of the Sense Hat with the 40 pins on the top of the Raspberry Pi.

When the Pi is powered up, an led should flash on the Sense Hat.

## Installing the Sense Hat Module
The module `sense_hat` should come installed by default on Raspberry Pi 3's. If not, it can be installed using
```
sudo apt-get update
sudo apt-get install sense-hat
sudo reboot
```
 To ensure connection, run the following python script:
```
from sense_hat import SenseHat
sense = SenseHat()
sense.show_message("Hello World!")
```
This should cause "Hello World!" to scroll across the LEDs atop the Sense Hat.

## Sense Hat Emulator
An emulated Sense Hat (also pre-installed) can also be run on a Raspberry Pi, if you need to test functionality but don't have the Sense Hat attached. To use it, simply replace the import statement with
```
from sense_emu import SenseHat
```
Most Sense Hat functionality can be emulated, but orientation and acceleration cannot.