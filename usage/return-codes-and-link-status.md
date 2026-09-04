# Return codes and link status

## API return codes

| Value | Name | Meaning |
| --- | --- | --- |
| `0` | `ISOTP_RET_OK` | Operation succeeded or a frame was accepted by the driver |
| `-1` | `ISOTP_RET_ERROR` | Invalid argument, incompatible receive mode, or permanent failure |
| `-2` | `ISOTP_RET_INPROGRESS` | Another segmented transmission is active |
| `-3` | `ISOTP_RET_OVERFLOW` | Payload exceeds the configured link buffer |
| `-4` | `ISOTP_RET_WRONG_SN` | Consecutive Frame has an unexpected sequence number |
| `-5` | `ISOTP_RET_NO_DATA` | No completed message or streaming chunk is available |
| `-6` | `ISOTP_RET_TIMEOUT` | Required protocol response missed its deadline |
| `-7` | `ISOTP_RET_LENGTH` | CAN frame or declared ISO-TP length is invalid |
| `-8` | `ISOTP_RET_NOSPACE` | Temporary driver backpressure, or streaming destination is too small |

## Link status

| Status | Meaning |
| --- | --- |
| `ISOTP_SEND_STATUS_IDLE` | No segmented transmission is active |
| `ISOTP_SEND_STATUS_INPROGRESS` | Consecutive Frames or Flow Control are pending |
| `ISOTP_SEND_STATUS_ERROR` | Transmission stopped; inspect `send_protocol_result` |
| `ISOTP_RECEIVE_STATUS_IDLE` | No message is being reassembled |
| `ISOTP_RECEIVE_STATUS_INPROGRESS` | Consecutive Frames are expected |
| `ISOTP_RECEIVE_STATUS_FULL` | A complete message or streaming chunk is available |

## Protocol results

| Name | Meaning |
| --- | --- |
| `ISOTP_PROTOCOL_RESULT_OK` | Completed without protocol error |
| `ISOTP_PROTOCOL_RESULT_TIMEOUT_A` | Reserved N_As timeout; not currently produced |
| `ISOTP_PROTOCOL_RESULT_TIMEOUT_BS` | Timed out waiting for Flow Control |
| `ISOTP_PROTOCOL_RESULT_TIMEOUT_CR` | Timed out waiting for a Consecutive Frame |
| `ISOTP_PROTOCOL_RESULT_WRONG_SN` | Consecutive Frame used the wrong sequence number |
| `ISOTP_PROTOCOL_RESULT_INVALID_FS` | Reserved invalid Flow Control status; not currently produced |
| `ISOTP_PROTOCOL_RESULT_UNEXP_PDU` | PDU arrived in an incompatible link state |
| `ISOTP_PROTOCOL_RESULT_WFT_OVRN` | Peer exceeded `ISO_TP_MAX_WFT_NUMBER` |
| `ISOTP_PROTOCOL_RESULT_BUFFER_OVFLW` | Peer reported overflow or receive buffer was too small |
| `ISOTP_PROTOCOL_RESULT_ERROR` | Reserved generic error; not currently produced |

Immediate API return codes describe the call just made. Protocol results describe the transport state machine's longer-lived outcome.
