# Using isotp-c in embedded applications

isotp-c is a small, platform-independent implementation of ISO 15765-2 (ISO-TP) for embedded C applications. It segments and reassembles payloads over Classical CAN and CAN FD while leaving CAN I/O, timing, and logging to your application.

The library is full duplex, uses no dynamic allocation, and requires only a C99 compiler. It supports:

- Classical CAN and CAN FD data lengths up to 64 bytes
- 12-bit and escaped 32-bit First Frame lengths
- Per-link transmit data length (`TX_DL`)
- Polling and optional completion callbacks
- Optional chunked reception for messages larger than the receive buffer
- Multiple CAN controllers through a per-link user argument
- Optional CAN FD and bit-rate-switch flags for the driver shim
- An opt-in, experimental CAN XL transport extension

The project was inspired by [openxc/isotp-c](https://github.com/openxc/isotp-c), but its implementation has been rewritten.

# Quick start

Add the repository to your CMake project and link the exported target:

```cmake
add_subdirectory(path/to/isotp-c)
target_link_libraries(my_app PRIVATE simon_cahill::isotp_c)
```

Provide the three platform functions declared by `isotp_user.h`:

```c
int isotp_user_send_can(uint32_t arbitration_id,
                        const uint8_t* data,
                        uint8_t size);
uint32_t isotp_user_get_us(void);
void isotp_user_debug(const char* message, ...);
```

Create a persistent link and buffers for one ISO-TP conversation:

```c
static IsoTpLink link;
static uint8_t tx_buffer[4095];
static uint8_t rx_buffer[4095];

isotp_init_link(&link, 0x7E0,
                tx_buffer, sizeof(tx_buffer),
                rx_buffer, sizeof(rx_buffer));
```

Route received CAN frames to the link, poll it regularly, and consume completed messages:

```c
if (can_id == 0x7E8) {
    isotp_on_can_message(&link, frame_data, frame_size);
}

isotp_poll(&link);

uint8_t payload[4095];
uint32_t received_size;
if (isotp_receive(&link, payload, sizeof(payload), &received_size)
        == ISOTP_RET_OK) {
    process_message(payload, received_size);
}
```

Send data with `isotp_send()`:

```c
const uint8_t request[] = { 0x22, 0xF1, 0x90 };
int result = isotp_send(&link, request, sizeof(request));
```

`ISOTP_RET_OK` means that the Single Frame or First Frame was accepted by the CAN driver. A multi-frame transfer continues from later calls to `isotp_poll()` and is complete only when `link.send_status` leaves `ISOTP_SEND_STATUS_INPROGRESS` or a configured transmit callback runs.

# Where to go next

- [Including isotp-c in your project](including-in-project)
- [Platform Integration](platform-integration)
- [Sending and Receiving](sending-and-receiving)
- [Default Configuration](default-configuration)
- [CAN FD](can-fd)
- [Streaming and Callbacks](streaming-and-callbacks)
- [Return Codes and Link Status](return-codes-and-link-status)

The source repository also contains [compile-checked examples](https://github.com/SimonCahill/isotp-c/tree/master/examples) and can generate a Doxygen API reference with `make docs`.
