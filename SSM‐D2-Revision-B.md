### Identification
The SSM-D2 Rev B has a black PCB and processor module.

It uses an [E07-900M10S](https://github.com/ghoti57/evofw3/wiki/CC1101#e07-900mm10s) (10x10 mm)

The LED is next to the SDA pin on the processor module

![SSM-D2 Rev B PCB](images/SSM-D2-Rev-B.jpg)
![SSM-D2 Rev B](images/SSM-D2-Rev-B-Antenna.jpg)

### Expected behaviour
1. When you plug the device into the Host USB port the LED will light.

2. When you open the serial port presented by the device from the Host the first line of output will report the firmware version like this:

**# evofw3 0.7.3**

3. Whenever the first message is received or transmitted the LED will go out.

4. Whenever another message is received or transmitted the LED will blink.
