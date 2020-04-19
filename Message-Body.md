# Message Body
Each message is made up of a sequence of MANDATORY and optional fields.
* The fields always appear in the same order.
* All the fields except payload are fixed length

## Message Fields

    <HEADER> <addr0> <addr1> <addr2> <param0> <param1> <OPCODE> <LENGTH> <PAYLOAD> <CHECKSUM>  
    <  1   > <  3  > <  3  > <  3  > <  1   > <  1   > <  2   > <  1   > <length > <   1    >  
  
### Header
A Mandatory field.  
This single byte field identifies the type of the message and which optional fields are present.  
The bits are used as follows `<00TTAAPP>` where 
* TT specifies the type of the message  
    `TT`  
    `00 RQ`  
    `01  W`  
    `10  I`  
    `11 RP`  

* AA specifies which address fields are present  
    `AA`  
    `00 addr0 + addr1 + addr2`  
    `01 addr2`  
    `10 addr0 + addr2`  
    `11 addr0 + addr1`  

* PP which params are present 
    `PP`  
    `1x Param 0 is present`  
    `x1 Param 1 is present`  

### Addr 0, Addr 1, Addr 2
Optional fields.  
Each address is specified by 24 bits in 3 bytes.  
The 24 bits specify two parts of the address as `<ttttttii iiiiiiii iiiiiiii>`  
`tttttt` specifies the type or class of device being addressed  
`ii iiiiiiiii iiiiiiii` is the type specific index  
These are printed as a pair of decimal values `TT:IIIIII`  

### Param 0, Param 1
Optional fields  

### Opcode
A mandatory field  

### Length
A mandatory field  

### Payload
A mandatory field  

### Checksum
A mandatory field  
