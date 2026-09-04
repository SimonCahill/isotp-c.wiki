# Sending and receiving

## Initialising a link

Allocate one link and two persistent buffers for each independent conversation:

```c
#define TX_ID 0x7E0u
#define RX_ID 0x7E8u

static IsoTpLink link;
static uint8_t send_buffer[4095];
static uint8_t receive_buffer[4095];

void transport_init(void) {
    isotp_init_link(&link, TX_ID,
                    send_buffer, sizeof(send_buffer),
                    receive_buffer, sizeof(receive_buffer));
}
```

The transmit buffer controls the largest payload you can send. Without [streaming](streaming-and-callbacks), the receive buffer must fit the complete incoming payload.

## Sending a payload

```c
const uint8_t request[] = { 0x22, 0xF1, 0x90 };
int result = isotp_send(&link, request, sizeof(request));
```

Possible immediate outcomes include:

- `ISOTP_RET_OK`: the Single Frame or First Frame was accepted by the driver
- `ISOTP_RET_INPROGRESS`: another segmented transmission is active
- `ISOTP_RET_OVERFLOW`: the payload does not fit the transmit buffer
- A driver error returned by `isotp_user_send_can()`

A successful return is not a completion notification for a segmented transfer. Continue calling `isotp_poll()` until the send status becomes idle or an error:

```c
if (link.send_status == ISOTP_SEND_STATUS_IDLE &&
    link.send_protocol_result == ISOTP_PROTOCOL_RESULT_OK) {
    /* Transfer completed. */
}
```

## Receiving CAN frames

Filter the response arbitration identifier in your CAN receive path:

```c
void on_can_frame(uint32_t can_id, const uint8_t* data, uint8_t size) {
    if (can_id == RX_ID) {
        isotp_on_can_message(&link, data, size);
    }
}
```

Do not route unrelated frames into a link. A valid frame may update receive state, update transmit flow-control state, or synchronously send a Flow Control frame.

## Consuming a completed message

```c
uint8_t payload[4095];
uint32_t payload_size;

int result = isotp_receive(&link, payload, sizeof(payload), &payload_size);
if (result == ISOTP_RET_OK) {
    process_message(payload, payload_size);
}
```

`isotp_receive()` copies at most the destination capacity and then releases the message. If the destination is too small, the uncopied remainder is discarded. It returns `ISOTP_RET_NO_DATA` if no message is ready and `ISOTP_RET_ERROR` when streaming is active or a receive callback owns delivery.

## Functional addressing

Use `isotp_send_with_id()` to override the configured transmit identifier for one request:

```c
int result = isotp_send_with_id(&link, FUNCTIONAL_REQUEST_ID,
                                request, sizeof(request));
```

ISO-TP functional requests must fit in a Single Frame. Keep the payload within `ISOTP_SF_MAX_PAYLOAD(isotp_get_tx_dl(&link))`; the library does not enforce this addressing rule.

## Shutting down

`isotp_destroy_link(&link)` clears the object but does not free either buffer.
