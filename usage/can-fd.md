# CAN FD

Compile the library with a maximum CAN data length of 12, 16, 20, 24, 32, 48, or 64 bytes. The default is 8-byte Classical CAN.

```bash
cmake -S . -B build-fd -Disotpc_MAX_CAN_FRAME_SIZE=64
cmake --build build-fd
```

The frame-size definition affects public structure sizes and must be identical in the library and all consumers.

## Selecting TX_DL per link

Each new link starts with `ISO_TP_DEFAULT_TX_DL`. A CAN FD build can use a smaller legal value for a particular peer:

```c
if (isotp_set_tx_dl(&link, 8) != ISOTP_RET_OK) {
    /* Invalid length or a segmented transmission is active. */
}
```

Read it with `isotp_get_tx_dl(&link)`. `TX_DL` cannot change during a segmented transmission. Receive data length (`RX_DL`) is learned independently from each incoming First Frame, so a CAN FD build can receive both Classical CAN and CAN FD traffic.

## Framing behavior

- For `TX_DL > 8`, Single Frames use the `SF_DL` escape format when required.
- First Frames use the full transmit data length.
- Longer frames are padded to a legal CAN FD data length.
- `ISOTP_SF_MAX_PAYLOAD(tx_dl)` returns the largest payload that fits in one frame.

## Passing frame flags to the driver

Enable frame flags when the driver cannot infer Classical CAN versus CAN FD from length:

```bash
cmake -S . -B build-fd \
      -Disotpc_MAX_CAN_FRAME_SIZE=64 \
      -Disotpc_ENABLE_CAN_SEND_FLAGS=ON \
      -Disotpc_ENABLE_CAN_FD_BRS=ON
```

```c
int isotp_user_send_can(uint32_t id, const uint8_t* data,
                        uint8_t size, uint8_t flags) {
    bool is_fd = (flags & ISOTP_CAN_FRAME_FLAG_FD) != 0u;
    bool use_brs = (flags & ISOTP_CAN_FRAME_FLAG_BRS) != 0u;
    return driver_send(id, data, size, is_fd, use_brs);
}
```

With the per-link user argument enabled too, the complete signature ends in `uint8_t flags, void* user_arg`.

See the [compile-checked CAN FD example](https://github.com/SimonCahill/isotp-c/blob/master/examples/isotp_example_can_fd.c).
