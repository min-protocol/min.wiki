## Layer 2 (Block messages)

Most small 8-bit microcontrollers do not have the space in RAM to store large blocks of data but there are applications where they may need to be sent (e.g. from a data table) or received (e.g. to store calibration data in non-volatile storage such as an SD card). Layer 2 defines how a block message is composed of Layer 1 frames.

## Interleaving

The transmission of multiple block messages must not be interleaved (i.e. there can be no more than one block message is being transmitted at the same time). This is a restriction in place to simplify block message handling on a small 8-bit microcontroller. Future versions of MIN may lift this restriction by allowing for implementations of MIN to negotiate their capabilities.

