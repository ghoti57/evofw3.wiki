# Hardware Platforms

A hardware platform capable of capturing the radio messages has two key components.  An MCU and a RADIO.

Currently all the MC chips that have been used so far are ATMega 8 bit microprocesors and the radio has been a CC1101.

The key requirements for the MCU are:  
* it has an interface available to configure and control the radio
* it has two digital input/output pins as the data interface to the radio

There are a number of methods for acquiring the RX data from the radio.  

## Software UART
This samples the RX data signal at 38400 Hz to extract the data bits.

This approach has a fundamental problem that the sampling clock, however accurate it is, is local to the receiver and totally independent of the clock used by the transmitter.

Any attempts to tune the receiver clock are pointless since each message can come from any one of a significant number of transmitters.

If the clocks are significantly different the stop/start bits will drift at the receiver compared to the transmitter and byte synchronisation will be lost.  To avoid this would require over-sampling of the data signal by at least 4 times and preferably 8 times the bit rate i.e. 152000 Hz to 304000 Hz.

To achieve this sampling rate would require interrupts at the corresponding frequency.  At the higher rate this is only about 50 cycles/sample for a 16MHZ MCU to collect, analyse the samples to determine a bit value, deal with the clock slip and generate the byte values.  Overall a very challenging problem.  


