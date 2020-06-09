# DTS92

* Radio: CC1100
* MCU:  ATM329P

## CC1100 Sequences
There are a number of command sequence sent to the CC1100 at different times in the activity cycle of the DTS92
### CC1100 Initialisation sequence
    Hard Reset
    SRES

    IOCFG2    0x0D
    IOCFG1    0x2E
    IOCFG0    0x2E
    PKTCTRL1  0x00
    PKTCTRL0  0x32

    FSCTRL1   0x06
    FSCTRL0   0x00
    FREQ2     0x21
    FREQ1     0x65
    FREQ0     0x90
    MDMCFG4   0x6A
    MDMCFG3   0x83
    MDMCFG2   0x10
    MDMCFG1   0x22
    MDMCFG0   0xF8
    DEVIATN   0x50

    MCSM0     0x18
    PATABLE   0xC6
    FOCCFG    0x16
    BSCFG     0x6C
    AGCTRL2   0x43
    AGCTRL1   0x40
    AGCTRL0   0x91
    FREND1    0xA6
    FREND0    0x10
    FSCAL3    0xE9

    FSCAL2    0x2A
    FSCAL1    0x00
    FSCAL0    0x1F
    FSTEST    0x59
    TEST2     0x81
    TEST1     0x35
    TEST0     0x09
    SIDLE
    SPWD
### Pre-transmit sequence
    IOCFG2    0x2E

    SIDLE
    STX
### Post-transmit sequence
    SIDLE

    SRX
### Power-on sequence
    SFSTXON
    IOCFG2    0x0D
    SRX
### Power-down sequence
    SIDLE
    IOCFG2    0x2E
    SPWD

## 

