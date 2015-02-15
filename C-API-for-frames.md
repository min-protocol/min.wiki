## A C API for MIN Layer 1 (frames)

A simple embedded C API for the frame layer is defined. This is a non-blocking and non-reentrant API (i.e. it must not be called recursively or called from interrupt handlers that can interrupt another API call). It is also restricted to handling a single serial link (a future version of this specification may change the API to support multiple links).

The header file that contains MIN API definitions (for both Layer 1 and Layer 2) is `min.h`.

### Calls from the application

There are two calls the application can make into the MIN layer:

    void min_tx_frame(uint8_t id, uint8_t payload[], uint8_t control);

The `min_tx_frame` call into the MIN layer queues a frame for transmission with a given `id` and `payload`. The `control` parameter indicates the length and must have a value between 0 and 15.

    void min_rx_byte(uint8_t byte);

The `min_rx_byte` call into the MIN layer indicates the given byte has been received from the serial line. It is typically called from a UART interrupt handler.

### Callbacks to the application

The MIN layer will make two different callbacks into the application to indicate certain events must be handled.

    void min_tx_byte(uint8_t byte);												

The `min_tx_byte` callback requires the application to queue the byte specified by `byte` on the serial line.

The `min_frame_received` function is a callback from the MIN software to a function implemented by the application developer where MIN indicates that a frame has been received with the given identifier and the given payload.

    void min_frame_received(uint8_t buf[], uint8_t control, uint8_t id);

The application should use `id` to decide how to use the payload. If the identifier is one assigned to a block message then the frame should be passed up to Layer 2 processing). If the identifier is assigned to a Layer 1 frame then `control` will indicate the length of the payload pointed to by `buf`. The application must copy any needed data from `buf[]` before the call returns since the memory is controlled by MIN and will be re-used.



