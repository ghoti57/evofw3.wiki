# Evohome Wireless Message Format

This wiki describes the format of the messages transmitted by devices in the Evohome system.

It does not describe the content or meaning of the messages, only the bitstream used to transmit them.

For messsage content and usage see [The Evohome Protocol wiki](https://github.com/Evsdd/The-Evohome-Protocol/wiki)

## Method of transmission
The messages are transmitted as a bitstream between devices using 868Mhz radios.

The bitstream is the output of an 8N1 serial UART at 38400 baud.  i.e. each 8 bits of message data are transmitted prefixed by a **START** bit and followed by a **STOP** bit.

The data bits are transmitted least significant bit first.

## Packet Format
Each message is transmitted in a **packet** which has a fixed 3-byte header and a fixed 1-byte trailer.

The packet is preceded by a training **pre-amble** and a 2-byte **sync-word**.  It is followed by more training bytes.

So the overall format of a packet is **`<pre-amble><sync-word><header><Evohome Message><trailer><training>`**

### Training
Training bytes are bytes with alternating **mark** (one) and **space** (zero) bits.  START and STOP bits around the training byte continue this pattern so that a sequence of training bytes are a continuous stream of zeros.  Since START is a **space** and STOP is a **mark** this fixes the value of a traininng byte as 0x55.

This appears in the bitstream as `0 10101010 1` or **`<S>10101010<p>`**

### Pre-amble
The pre-amble is a sequence of training bytes that provide bit level timing for the bitstream.

It will appear as **`<S>10101010<p><S>10101010<p><S>10101010<p><S>10101010<p>`**

### Sync-Word
The Sync-Word is a two byte pattern that provides byte level alignment for the rest of the packet.

The byte values are 0xFF and 0x00.  These will appear in the bitstream as **`<S>11111111<p><S>00000000<p>`**
This is the only place in a properly formatted message that 9 consecutive space bits will be found i.e. **`<S>00000000`**

### Header
The header is a fixed 3 byte sequence which acts a signature to identify the message as an evohome message.

The byte values are **`0x33,0x55,0x53`**

### Trailer 
The trailer is a single byte with the value **`0x35`**.  This is a value that cannot appear as a byte in the Evohome Message itself and marks the end of the actual message.
