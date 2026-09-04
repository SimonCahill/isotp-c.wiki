# Streaming and callbacks

Streaming and completion callbacks are independent, opt-in features. Neither removes the need to route frames or call `isotp_poll()`.

## Receiving messages in chunks

Enable streaming when an incoming payload may exceed the receive buffer:

```bash
cmake -S . -B build-streaming -Disotpc_ENABLE_STREAMING=ON
```

The library pauses the sender with Flow Control when its buffer fills. Consume the chunk to let reception continue:

```c
uint8_t chunk[64];
uint32_t chunk_size;
bool complete;

int result = isotp_receive_streaming(&link, chunk, sizeof(chunk),
                                     &chunk_size, &complete);
if (result == ISOTP_RET_OK) {
    store_chunk(chunk, chunk_size, complete);
}
```

The destination must fit the entire available chunk. Otherwise the call returns `ISOTP_RET_NOSPACE` and retains it. Use this API consistently for a streaming message; `isotp_receive()` returns `ISOTP_RET_ERROR` while one is active.

## Completion callbacks

Enable callbacks with `-Disotpc_ENABLE_TRANSCEIVE_EVENTS=ON`, then register them after link initialisation:

```c
static void transmit_complete(void* completed_link,
                              uint32_t size, void* user_arg) {
    /* Transfer completed successfully. */
}

static void receive_complete(void* completed_link,
                             const uint8_t* data,
                             uint32_t size, void* user_arg) {
    process_message(data, size);
}

isotp_set_tx_done_cb(&link, transmit_complete, NULL);
isotp_set_rx_done_cb(&link, receive_complete, NULL);
```

A transmit callback runs synchronously from `isotp_send()` for a Single Frame, or from `isotp_poll()` after the final Consecutive Frame. A receive callback runs from the incoming-frame handler when the message completes. Its data points into the link buffer and is valid only during the callback.

Registering a receive callback transfers delivery to it, so `isotp_receive()` returns `ISOTP_RET_ERROR`. Oversized streaming messages still use `isotp_receive_streaming()`. Pass `NULL` to unregister a callback.

See the [streaming example](https://github.com/SimonCahill/isotp-c/blob/master/examples/isotp_example_streaming.c) and [callback example](https://github.com/SimonCahill/isotp-c/blob/master/examples/isotp_example_callbacks.c).

| Requirement | Recommended API |
| --- | --- |
| Messages fit in RAM; main-loop processing | `isotp_receive()` |
| Immediate completion notification | Receive callback |
| Incoming messages may exceed RAM buffer | `isotp_receive_streaming()` |
| Polling-only transmit completion | `send_status` and `send_protocol_result` |
| Event-driven transmit completion | Transmit callback |
