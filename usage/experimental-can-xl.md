# Experimental CAN XL extension

> [!WARNING]
> ISO 15765-2:2024 covers Classical CAN and CAN FD, not CAN XL. isotp-c's CAN XL support is an experimental extension that reuses the established PCI encodings in byte-granular CAN XL frames.

Enable it explicitly:

```bash
cmake -S . -B build-xl -Disotpc_ENABLE_CAN_XL=ON
cmake --build build-xl
```

With Make, use `make ENABLE_CAN_XL=ON MAX_CAN_XL_FRAME_SIZE=2048 all`. Direct builds must define `ISO_TP_ENABLE_CAN_XL` consistently and compile both `isotp.c` and `isotp_can_xl.c`.

## Initialising a link

```c
static IsoTpLink link;
static uint8_t tx_buffer[8192];
static uint8_t rx_buffer[8192];

const IsoTpCanXlMetadata metadata = {
    .priority_id = 0x123u,
    .acceptance_field = 0x12345678u,
    .vcid = 0u,
    .sdt = 0u,
    .flags = 0u,
};

int result = isotp_init_link_xl(&link, &metadata, 2048u,
                                tx_buffer, sizeof(tx_buffer),
                                rx_buffer, sizeof(rx_buffer));
```

The XL transmit data length is byte-granular from 8 through the compiled maximum. Use `isotp_set_tx_dl_xl()` and `isotp_get_tx_dl_xl()` while the link is idle.

## Driver and receive hooks

```c
int isotp_user_send_can_xl(const IsoTpCanXlFrame* frame) {
    /* Copy frame data and metadata before returning. */
    return xl_driver_send(frame);
}

void on_can_xl_frame(const IsoTpCanXlFrame* frame) {
    isotp_on_can_xl_message(&link, frame);
}
```

Use `isotp_send()` with configured metadata, or `isotp_send_can_xl_with_metadata()` for a one-transfer override. `isotp_send_with_id()` is rejected because one identifier cannot represent complete XL metadata.

Single Frames are limited to 255 payload bytes. Larger payloads are segmented. XL frames are never padded, and TX_DL is a ceiling—a First Frame can be shortened so a segmented message still contains a Consecutive Frame.

See the [CAN XL example](https://github.com/SimonCahill/isotp-c/blob/master/examples/isotp_example_can_xl.c).
