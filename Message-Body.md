# Message Body
Each message is made up of a sequence of MANDATORY and optional fields.
* The fields always appear in the same order.
* All the fields except payload are fixed length

## Message Fields

    <HEADER> <addr0> <addr1> <addr2> <param0> <param1> <OPCODE> <LENGTH> <PAYLOAD> <CHECKSUM>  
    <  1   > <  3  > <  3  > <  3  > <  1   > <  1   > <  2   > <  1   > <length > <   1    >  
  
### Header
A Mandatory field  

### Addr 0, Addr 1, Addr 2
Optional fields  

### Param 0, Param 1
Optional fields  

### Opcode
A mandatory field  

### Length
A Mandatory field  

### Payload
A mandatory field  

### Checksum
A Mandatory field  
