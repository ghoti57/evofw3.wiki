# Message Format
111
Each message is made up of a sequence of mandatory and optional fields.
* The fields always appear in the same order.
* All the fields except payload are fixed length

## Message Fields

    < header><addr1><addr2><addr3><opcode><length><payload><checksum>  
    <   1   ><  6  ><  6  ><  6  ><  2   ><  1   ><length ><   1    >  
  
