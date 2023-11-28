### Identification
The original SSM-D2 has a blue PCB and processor module.

It uses an [E07-900M10S](https://github.com/ghoti57/evofw3/wiki/CC1101#e07-900m10s) (14x20 mm)

The LEDs are visible through the holes on the bottom of the PCB

![SSM-D2 PCB](images/SSM-D2.jpg)
![SSM-D2](images/SSM-D2-Antenna.jpg)


### Expected behaviour
1. When you plug the device into the Host USB port one of the two LEDs should light.

2. When you open the serial port presented by the device from the Host the first line of output will report the firmware version like this:

**# evofw3 0.7.1**

and the second LED will light.

3. Whenever a message is received or transmitted the second LED will flicker.
