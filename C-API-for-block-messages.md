## A C API for Layer 2 (block messages)

This simple embedded C API is built on top of the [[Layer 1 API|C-API-for-frames]] and the same restrictions apply (the API is non-reentrant and non-blocking and operates on one serial link only). The API is structured this way because a microcontroller receiving a block message may not have enough RAM to buffer the whole block message but nevertheless still need to process block data. For example, it may have an SD card interface and need to receive data from a PC connected via MIN and copy it to the SD card.

### Calls from the application to the MIN layer

    void min_received_rx_block_frame(uint8_t buf[], uint8_t rx_control, uint8_t id);

The `min_received_rx_block_frame` call is made by the application to indicate that a block message frame has been received. Typically this call will be made from the `frame_received` callback from the [[Layer 1 API|C-API-for-frames]] after it sees that the identifier refers to a block message.

    uint8_t do_min_tx_fragment(void);

The `do_min_tx_fragment` call is made periodically from the sending application. This call drives the block message state machine.

The call returns the status of the block message sending, with constants defined as follows:

- `SENDING_FIRST` A block message transmission is beginning
- `SENDING_REST` A block message transmission is ongoing
- `TX_COMPLETED` No block message transmission is happening

    void min_tx_block(uint8_t id);

The `min_tx_block` call instructs the Layer 2 implementation to initiate the sending of a block message with the given identifier `id`. It should only be made when there is no outgoing block message underway (i.e. the `send_fragment` call has returned `TX_COMPLETED`) because interleaving of block messages is not permitted in MIN.

### Callbacks from MIN to the application
    void min_abort_rx_block(uint8_t id);

    void min_received_rx_block_fragment(uint8_t buf[], uint8_t frame_size, uint8_t id, uint8_t first, uint8_t last);

The `min_received_rx_block_fragment` callback is made from the MIN layer to the application to indicate a fragment of block message data has been received correctly so far. The `first` parameter is a flag indicating that the fragment is the first part of a new block message, and the `last` parameter indicates that it is the final part of the message. The application must copy the fragment data and process it before returning.

    struct min_tx_fragment min_get_tx_block_fragment(uint8_t id, uint8_t first);

The `min_get_tx_block_fragment` callback is made to request the application supply the next piece of the given block message. The `first` parameter indicates whether the application should start the fragment from the beginning of the block message. The function returns a `min_tx_fragment` structure that contains three members:

- `src` A pointer to a block of bytes containing the fragment payload
- `length` The number of bytes in the fragment (a fragment must contain 15 bytes or fewer)
- `last` A flag indicating if the fragment is the last one of the block message

    uint8_t min_tx_space(void);

The `min_tx_space` callback asks the application how much space there is in the serial transmission buffer. If there isn't space to queue the MIN frame containing the fragment then the transmission is held over.