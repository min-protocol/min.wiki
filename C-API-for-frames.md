## A C API for MIN Layer 1 (frames)

A simple embedded C API for the frame layer is defined. This is a non-blocking and non-reentrant API (i.e. it must not be called recursively or called from interrupt handlers that can interrupt it). It is also restricted to handling a single serial link (a future version of this specification may enhance the API to support multiple links).

### Calls from the application

    void tx_frame(uint8_t id, uint8_t payload[], uint8_t control);

The `tx_frame` call queues a frame for transmission with a given `id` and `payload`. The `control` parameter indicates the length and must have a value between 0 and 15. The `id` parameter must not be `0xff`.



