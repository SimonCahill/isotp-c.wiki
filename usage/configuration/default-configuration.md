# Default configuration

isotp-c defaults to a padded, 8-byte Classical CAN build. Optional functionality is compiled out so constrained applications only pay for features they use.

Use CMake options when consuming the CMake target, uppercase Make variables with the native Makefile, or the matching compile-time definitions when compiling the sources directly.

| Capability | CMake option | Make variable | Compile-time definition | Default |
| --- | --- | --- | --- | --- |
| Namespaced staged headers | `isotpc_USE_INCLUDE_DIR` | `USE_INCLUDE_DIR` | — | `OFF` |
| Static library | `isotpc_STATIC_LIBRARY` | `USE_STATIC_LIBRARY` | — | `OFF` |
| PIC static library | `isotpc_STATIC_LIBRARY_PIC` | `ENABLE_STATIC_LIBRARY_PIC` | — | `OFF` |
| Frame padding | `isotpc_PAD_CAN_FRAMES` | `ENABLE_FRAME_PADDING` | `ISO_TP_FRAME_PADDING` | `ON` in supplied builds |
| Padding byte | `isotpc_CAN_FRAME_PAD_VALUE` | `CAN_FRAME_PAD_VALUE` | `ISO_TP_FRAME_PADDING_VALUE` | `0xAA` |
| Maximum CAN data length | `isotpc_MAX_CAN_FRAME_SIZE` | `MAX_CAN_FRAME_SIZE` | `ISO_TP_MAX_CAN_FRAME_SIZE` | `8` |
| Initial per-link TX_DL | `isotpc_DEFAULT_TX_DL` | `DEFAULT_TX_DL` | `ISO_TP_DEFAULT_TX_DL` | Maximum CAN data length |
| CAN driver user argument | `isotpc_ENABLE_CAN_SEND_ARG` | `ENABLE_CAN_SEND_ARG` | `ISO_TP_USER_SEND_CAN_ARG` | `OFF` |
| CAN frame flags | `isotpc_ENABLE_CAN_SEND_FLAGS` | `ENABLE_CAN_SEND_FLAGS` | `ISO_TP_USER_SEND_CAN_FLAGS` | `OFF` |
| CAN FD bit-rate switch | `isotpc_ENABLE_CAN_FD_BRS` | `ENABLE_CAN_FD_BRS` | `ISO_TP_CAN_FD_USE_BRS` | `OFF` |
| Experimental CAN XL | `isotpc_ENABLE_CAN_XL` | `ENABLE_CAN_XL` | `ISO_TP_ENABLE_CAN_XL` | `OFF` |
| Maximum CAN XL data length | `isotpc_MAX_CAN_XL_FRAME_SIZE` | `MAX_CAN_XL_FRAME_SIZE` | `ISO_TP_MAX_CAN_XL_FRAME_SIZE` | `2048` |
| Transmit/receive callbacks | `isotpc_ENABLE_TRANSCEIVE_EVENTS` | `ENABLE_TRANSCEIVE_EVENTS` | Callback macros below | `OFF` |
| Chunked receive | `isotpc_ENABLE_STREAMING` | `ENABLE_STREAMING` | `ISO_TP_ENABLE_STREAMING` | `OFF` |
| No formatted diagnostics | `isotpc_NO_FORMATTED_ERRORS` | `NO_FORMATTED_ERRORS` | `ISO_TP_NO_FORMATTED_ERRORS` | `OFF` |

## Protocol defaults

| Definition | Default | Meaning |
| --- | --- | --- |
| `ISO_TP_DEFAULT_BLOCK_SIZE` | `8` | Consecutive Frames accepted before another Flow Control frame |
| `ISO_TP_DEFAULT_ST_MIN_US` | `0` | Minimum requested separation between Consecutive Frames, in microseconds |
| `ISO_TP_MAX_WFT_NUMBER` | `1` | Maximum accepted Flow Control Wait frames |
| `ISO_TP_DEFAULT_RESPONSE_TIMEOUT_US` | `100000` | Timeout for required Flow Control or Consecutive Frames |

Keep the response timeout below half the range of the 32-bit microsecond clock so wrap-safe comparisons remain unambiguous.

## Callback selection

`isotpc_ENABLE_TRANSCEIVE_EVENTS=ON` enables both completion callbacks by default. They can be narrowed with `isotpc_ENABLE_TRANSMIT_COMPLETE_CALLBACK` and `isotpc_ENABLE_RECEIVE_COMPLETE_CALLBACK`. Direct source builds define `ISO_TP_TRANSMIT_COMPLETE_CALLBACK` and/or `ISO_TP_RECEIVE_COMPLETE_CALLBACK`.

## ABI consistency

Frame-size, CAN XL, streaming, callback, driver-argument, and driver-flag settings can alter public declarations or `IsoTpLink` layout. They must be identical while compiling isotp-c and every translation unit that includes its headers.

## Minimal-libc builds

Define `ISO_TP_NO_FORMATTED_ERRORS` to remove the library's use of `snprintf`. Diagnostic messages still reach `isotp_user_debug()`, but two formatted values are omitted. Defining `NDEBUG` also disables assertions; do this only when the size tradeoff is intentional.
