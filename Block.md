## Layer 2 (Block messages)

Most small 8-bit microcontrollers do not have the space in RAM to store large blocks of data but there are applications where they may need to be sent (e.g. from a data table) or received (e.g. to store calibration data in non-volatile storage such as an SD card). Layer 2 defines how a block message is composed of Layer 1 frames.

## Interleaving

The transmission of multiple block messages must not be interleaved (i.e. there can be no more than one block message is being transmitted at the same time). This is a restriction in place to simplify block message handling on a small 8-bit microcontroller. Future versions of MIN may lift this restriction by allowing for implementations of MIN to negotiate their capabilities.

## Frame format

A block message consists of the transmission of a sequence of Layer 1 frames where all the frames have the same identifier. The payload of the block message is assembled from the payload of each of these frames. The control byte of the frame is defined as shown below:

    +------------+------------+------------+------------+------------+------------+------------+------------+
    |  Sequence  |  Sequence  |    First   |    Last    |  Length 3  |  Length 2  |  Length 1  |  Length 0  |
    |   (MSB)    |   (LSB)    |            |            |            |            |            |            |         
    +------------+------------+------------+------------+------------+------------+------------+------------+

Bit 5 ('First') is a flag that when having a value 1 indicates that the frame is the first one of a sequence forming a block message. Bit 4 ('Last') is a flag that when having a value 1 indicates that the frame is the last one of a sequence forming a block message. Naturally if both bits 5 and 4 are set then the block message is composed of a single Layer 1 frame.

Bits 7 and 6 are the most- and least-significant bits respectively of a two-bit sequence number.

## Sequence number

The sequence number is incremented modulo 4 for each subsequent Layer 2 frame in the block message (i.e. rolling over from 3 to 0). The initial value of the sequence number when the First bit is set is chosen arbitrarily by the sender.

## Block message reception

The reception of a block message is abandoned if any of the following occur:

- Reception of a frame of a given identifier with a sequence number that is not one more than the previously received frame of the same identifier (i.e. there is a missing or discarded frame)

- Reception of a frame with a given identifier with the First bit set before a frame of the same identifier with the Last bit set was received (i.e. the message was not transmitted completely before a new one was started).

- If the first frame of a block message with an identifier is received (block messages may not be interleaved, the start of new block message causes the previous one to be discarded).

A block message may contain more data than the receiving microcontroller can buffer before processing. A typical implementation will pass each frame to the application for processing in advance of the final reception of the message. If the block message is discarded then the implementation must indicate to the application that the reception has failed and that the application should roll back (in an application-specific way) the processing of the data it has been given.

## Block message transmission

The number of payload bytes in a given Layer 2 frame is determined by the sending implementation and may vary between frames (there is no requirement for the sender to fully pack a frame and frames with zero payload bytes are permitted).
