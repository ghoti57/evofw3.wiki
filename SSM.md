## SSM

The SSM is a USB module based on a SS Micro Atmega32u4 [(e.g.)](https://www.ebay.co.uk/itm/142763089680?hash=item213d57df10:g:ZrMAAOSweMVa2Dtn)

It uses a custom PCB that can carry either a green or red cc1101 module.
The PCB has header connections for the SS MIcro PCB and either a through hole or edge mounted antenna connector.


![SSM PCB](images/ssm-pcb.jpg)

The kit for the entire module comprises a PCB, SS Micro, CC1101, Antenna connector and antenna

![SSM KIT](images/ssm_red_kit.jpg)

![SSM KIT](images/ssm(r)-a.jpg)![SSM KIT](images/ssm(r)-b.jpg) 
The SSM micro can be attached either side of the PCB but it is important to ensure that the USB connectors are visible when the green module side.
The antenna can also be mounted either side of the PCB

## SSM-D2
The latest version of an Atmega32U4 based device from [Indalo Tech](https://indalo-tech.onlineweb.shop/product/ssm-d2)

### Reprogramming Instructions
1. Install the Arduino GUI (version >= 1.8.13)
* Select _File, Preferences_ and paste the following link into _Additional Board Manager URLs_ https://raw.githubusercontent.com/ghoti57/evofw3_avr/master/package_evofw3_boards_index.json
*. Close Preferences
2. Configure Arduino
* Select _Tools, Board, Boards Manager_
  * type **evofw3** in the search bar
  * click on install in _Evofw3 avr boards_
  * close _Boards Manager_
* Select _Tools, Board, Evofw3 avr Boards_
  * Select _atmega32u4 (HW UART)_
* Select _Tools, Processor_
  * Select _atmega32u4 (5V 16Mhz)_
* Select _Tools, Pinout_
  * Select _Pro Micro_
3. Get a copy of **evofw3**
* open evofw3.ino in Arduino
4. Plug in the SSM-D2
* In Windows Device Manager you should see an new COM Port appear as a _USB Serial Device_
* Select _Tools, Port_ and choose the new COM Port
* Select _Sketch, Verify/Compile_
* Select _Sketch, Upload_

### Recovery Instructions
If you have attempted to reprogram an SSM-D2 without correctly selecting the options described in 2 above the firmware will not boot correctly and the COM Port will not be visible and/or neither LED will light

If you have a _DEAD_ device you can verify this is the problem by monitoring Device Manager and pressing the reset button on the PCB.  On windows you will hear an audio signal that a device has been detected and you will see a COM Port labeled _Arduino Micro Bootloader (COMz)_.  This COM port will disappear after 8-10 seconds.

To reprogram the device from this state follow steps 1 and 2 as above and then
* In _Files, Preferences_
  * Select Show verbose output during **compilation** and **upload**
* Select _Tools, Port_ and choose **ANY** visible COM Port that is not being used by another application (COMx)
* Select _Sketch, Verify/Compile_
* Select _Sketch, Upload_
  * Monitor the arduino console output until you see a line saying  
**Forcing reset using 1200bps open/close on port COMx**  
followed by multiple occurrences of a line similar to  
**PORTS {COMx, COMy4, } / {COMx, COMy, } => {}** 
  * **AS SOON AS YOU SEE THIS LINE, PRESS THE SSM-D" _reset_ button**
  * the last line should change to something like  
**PORTS {COMx, COMy, } / {COMx, COMy, COMz, } => {COMz, }**  
and upload should proceed 
    * If you are too slow just try _upload_ again
    * if you don't see either of the lines described and/or get an error message try _upload_ a couple of times and then try again with a different COM port

You should now have a correctly programmed SSM-D2  