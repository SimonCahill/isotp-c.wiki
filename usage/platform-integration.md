# Platform integration

isotp-c owns the transport state machine. Your application owns CAN routing, frame transmission, timekeeping, logging, scheduling, and concurrency.

## Required functions

Implement the declarations from `isotp_user.h` once in your application:

```c
int isotp_user_send_can(uint32_t arbitration_id,
                        const uint8_t* data,
                        uint8_t size) {
    return driver_send(arbitration_id, data, size);
}

uint32_t isotp_user_get_us(void) {
    return platform_monotonic_microseconds();
}

void isotp_user_debug(const char* message, ...) {
    (void)message; /* Logging may be a no-op. */
}
```

`isotp_user_send_can()` must copy or synchronously submit the frame before returning. The `data` pointer is valid only for the call. Return `ISOTP_RET_OK` when accepted, `ISOTP_RET_NOSPACE` for retryable queue backpressure, or `ISOTP_RET_ERROR` for permanent failure.

The microsecond clock must be monotonic and advance independently of how often it is read. Natural wraparound at `UINT32_MAX` is supported.

## Routing received frames

Filter each CAN frame in the application and route it to the correct link:

```c
switch (can_id) {
case ECU_A_RESPONSE_ID:
    isotp_on_can_message(&ecu_a_link, data, size);
    break;
case ECU_B_RESPONSE_ID:
    isotp_on_can_message(&ecu_b_link, data, size);
    break;
default:
    break;
}
```

One `IsoTpLink` represents one independent, full-duplex conversation. Use separate links when conversations can have independent state.

## Polling and scheduling

Call `isotp_poll()` regularly for every active link. Polling advances segmented sends and enforces timeouts, and remains required when callbacks are enabled. The interval must be short enough for the configured separation time and response deadline.

## Multiple CAN controllers

Enable `isotpc_ENABLE_CAN_SEND_ARG` to append a `void*` context to the send hook:

```c
int isotp_user_send_can(uint32_t id, const uint8_t* data,
                        uint8_t size, void* arg) {
    CanController* controller = (CanController*)arg;
    return can_send(controller, id, data, size);
}

isotp_init_link(&link, tx_id, tx_buffer, sizeof(tx_buffer),
                rx_buffer, sizeof(rx_buffer));
link.user_send_can_arg = &can_controller_2;
```

When frame flags are also enabled, the `uint8_t flags` parameter comes before the user argument.

## Concurrency and lifetime

- Serialise every call operating on the same link, including receive-ISR delivery, polling, sends, and message consumption.
- The `IsoTpLink` and both caller-owned buffers must remain valid for the complete lifetime of the link.
- `isotp_send()` copies its payload, so the caller may reuse the source buffer immediately.
- `isotp_destroy_link()` clears state and callback registrations; it frees no memory.
