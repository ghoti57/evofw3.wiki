# Message Format
Each message is made up of a sequence of MANDATORY and optional fields.
* The fields always appear in the same order.
* All the fields except payload are fixed length

## Message Fields

    <HEADER> <addr0> <addr1> <addr2> <param0> <param1> <OPCODE> <LENGTH> <PAYLOAD> <CHECKSUM>  
    <  1   > <  6  > <  6  > <  6  > <  1   > <  1   > <  2   > <  1   > <length > <   1    >  
  
