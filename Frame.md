## Frame structure

A MIN frame consists of the following fields:

* Start of frame (3 bytes)
* Identifier (1 byte)
* Control (1 byte)
* Payload (up to 15 bytes)
* Checksum (2 bytes)
* End of frame (1 byte)

It is shown in the diagram below:

    +------------+------------+------------+------------+------------+------------+------------+- - - - -+------------+------------+------------+------------+
    |    SOF 0   |    SOF 1   |    SOF 2   | Identifier |  Control   | Payload 0  | Payload 1  |         | Payload 14 |  Checksum  |  Checksum  |    EOF     |
    |    0xAA    |    0xAA    |    0xAA    |            |            |            |            |         |            |   (MSB)    |   (LSB)    |    0x55    |
    +------------+------------+------------+------------+------------+------------+------------+- - - - -+------------+------------+------------+------------+

The three SOF (Start-of-frame) bytes are the header that mark the beginning of a frame. If three 0xAA bytes in a row are received then this always indicates a new frame has started and the receiver must prepare to receive the rest of the frame; any incomplete frame reception prior to the reception of this header must be discarded.

An implementation of MIN is free to use the header to perform automatic baud rate detection (the value 0xAA in binary is 10101010 and this ensures there will be a sequence of the shortest pulses possible and hence the baud rate can be determined dynamically).

The Identifier byte is an indication to the application layer on how to treat the payload. If multiple serial lines running MIN are to be connected to a single microcontroller then the system designer must allocate identifiers to the application such that each identifier is used on at most one serial line.

The Control byte manages the control of the reception of the frame. It is defined by the diagram below:

    +------------+------------+------------+------------+------------+------------+------------+------------+
    |  Reserved  |  Reserved  |  Reserved  |  Reserved  |  Length 3  |  Length 2  |  Length 1  |  Length 0  | 
    |    (0)     |     (0)    |    (0)     |    (0)     |            |            |            |            |         
    +------------+------------+------------+------------+------------+------------+------------+------------+

The most-significant four bits are reserved for use in block messages ([[Layer 2|layer2]]). If a frame is not part of a block message then these bits must be set to zero. The bottom four bits indicate the number of payload bytes.

The payload of a frame can be up to 15 bytes (a zero-byte payload frame is permitted and will typically be used by the application to indicate an event has occurred). The payload bytes used to encode sensor and command data as words greater than a byte must be stored in network order. Network order is big endian (i.e. most significant byte transmitted first). The specific placement of words within a frame is determined by the application layer.

The Checksum is a 16-bit number transmitted in network order and is computed over the Identifier, Control and Payload bytes.

The EOF (end-of-frame) byte indicates the frame reception has completed and that the receiving software can pass the frame up to a higher layer if the frame is well-formed.

## Byte stuffing

In order to prevent any part of the frame body transmitting three 0xAA bytes in a row (and thus producing a false SOF header) the frame body (identifier, control, payload and checksum) is subject to byte stuffing as follows:

- For the transmission of a frame body if two 0xAA bytes in a row are transmitted a stuff byte with value 0x55 is inserted into the transmitted byte stream.
- For the reception of a frame body if two 0xAA bytes in a row are received then the next received byte is discarded.

## Checksum and frame validity

The checksum algorithm used for MIN is the 15-bit version of [Fletcher’s checksum(https://en.wikipedia.org/wiki/Fletcher's_checksum).

A received frame is valid if and only if all of the following are true:

* The checksum calculated over the Identifier, Control, and Payload bytes match the received checksum
* The SOF bytes at the beginning of the frame have the value 0xAA
* The EOF byte at the end of the frame (as delimited by the number of payload bytes) has the value 0x55
* All discarded stuff bytes have the value 0x55

An invalid frame is always discarded and never passed up to a higher layer.

