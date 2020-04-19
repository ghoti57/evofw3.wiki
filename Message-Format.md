# Message Format

## Packet Format Summary
In summary, the overall structure of a transmitted packet is  

    <           pre-amble                  ><    sync-word     ><         header             >< Message Body ><trailer ><train   >  
    <   55   ><   55   ><   55   ><   55   ><   FF   ><   00   ><   33   ><   55   ><   53   >< Message Body ><   35   ><   55   >  
    S10101010pS10101010pS10101010pS10101010pS11111111pS00000000pS11001100pS10101010pS11001010p< Message Body >S10101100pS10101010p  
  
