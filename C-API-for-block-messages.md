## A C API for Layer 2 (block messages)

This simple embedded C API is built on top of the [[Layer 1 API|C-API-for-frames]] and the same restrictions apply (the API is non-reentrant and non-blocking and operates on one serial link only).

### Calls from the application to the MIN layer

    void received_rx_block_frame(uint8_t buf[], uint8_t rx_control, uint8_t id);

The `received_rx_block_frame` call is made by the application to indicate that a block message frame has been received. Typically this call will be made from the `frame_received` callback from the [[Layer 1 API|C-API-for-frames]] after it sees that the identifier refers to a block message.

    uint8_t send_fragment(void);

The `send_fragment` call is made periodically from the sending application. This call drives the block message state machine and it is up to the system designer to ensure that this call is made no faster than the allocated buffering for the serial link can handle (if the call is made so frequently such that the serial link buffer overflows, data will be lost and the receiver will abort the reception of the block message).

A fragment will be up to 15 bytes of application data. The MIN framing overhead (including stuff bytes) is up to 14 bytes for a 15 byte payload frame and so up to 29 bytes are sent on the wire for a fragment. The application designer can use this information along with the baud rate of the link to determine the maximum rate at which this API call can be made.

The call returns the status of the block message sending, with constants defined as follows:

- `SENDING_FIRST`: A block message transmission is beginning
- `SENDING_REST`: A block message transmission is ongoing
- `TX_COMPLETED`: No block message transmission is happening

