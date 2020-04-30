## Soldering GPS Hat
Light soldering is required to prepare the GPS Hat for use. The 40-pin connector must be soldered to the 40 through-holes on the GPS Hat board. This can be done quickly and by anyone with basic soldering abilities. YouTube videos can be used for instruction.

## Connecting GPS Hat to Raspberry Pi
Power off the Pi and connect the 40-pin connector soldered to the bottom of the GPS Hat with the 40 pins on the top of the Raspberry Pi.

When the Pi is powered up, an LED should flash on the Sense Hat.

## Establishing a GPS Fix
For the GPS Hat to give reliable information, it must first acquire a "fix" on its location. This is done by locating GPS satellites using the GPS Hat's onboard antenna (the tan square). This can take time, and is best performed either outside or near a window, with a clear view of the sky. The LED indicator next to the tan square on the GPS will blink once per second when no fix has been established. When a fix is established, the blinking will slow to roughly once per every ten seconds.

## Testing GPS Hat and GPS Fix
Running the following script from the command line will display the GPS Hat's incoming data in a formatted window in your terminal:
```
sudo gpsd /dev/ttyAMA0 -F /var/run/gpsd.sock
gpsmon /dev/serial0
```
Doing this can confirm that the GPS Hat is interfacing properly with your Raspberry Pi. Also, if a fix has been established, coordinate data will populate the display. If no fix has been established, much of the display will appear blank.

This script cannot be run while other functions attempt to use the GPS Hat, as it is using the only available serial port.