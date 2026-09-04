# FAQs

- Does isotp-c allocate memory?

> No. The application owns every `IsoTpLink` and its transmit and receive buffers. Keep them alive for the complete lifetime of the link.

- Does it require an operating system?

> No. A C99 compiler and three application-provided platform hooks are sufficient.

- Can I use it from C++?

> Yes. The public API uses `extern "C"` when included from C++.

- Does it support CAN FD?

> Yes. Build with `ISO_TP_MAX_CAN_FRAME_SIZE` set to 12, 16, 20, 24, 32, 48, or 64. See [CAN FD](can-fd).

- Does it support CAN XL?

> An opt-in experimental extension is available, but ISO 15765-2:2024 itself does not cover CAN XL. See [Experimental CAN XL](experimental-can-xl).

- Does `isotp_send()` block until the whole message is sent?

> No. It sends a Single Frame or begins a segmented transfer with the First Frame. Continue calling `isotp_poll()` and inspect `link.send_status`, or register a transmit callback.

- How often should I call `isotp_poll()`?

> Often enough to meet the configured separation time and response timeout. The exact interval depends on the application and peer. Polling remains required with callbacks.

- Why is no receive arbitration identifier passed during initialisation?

> CAN filtering and routing remain the application's responsibility. This keeps the library independent of the CAN driver.

- Can one link handle several ECUs?

> Use one link per independent conversation. Calls on one link must be serialised, while separate links may progress independently.

- What happens when my receive buffer is too small?

> Without streaming, an oversized First Frame is rejected with an Overflow Flow Control frame. Enable streaming when messages may not fit in RAM.

- Can I reuse the payload passed to `isotp_send()`?

> Yes. The payload is copied into the link's transmit buffer before the call returns.

- What if the destination passed to `isotp_receive()` is too small?

> The function copies what fits and releases the message; the remainder is discarded.

- Can I use functional addressing?

> Use `isotp_send_with_id()` for a one-time identifier override. Functional requests must fit in a Single Frame; the library does not enforce this addressing rule.

- Can I remove the `snprintf` dependency?

> Yes. Define `ISO_TP_NO_FORMATTED_ERRORS`, or enable `isotpc_NO_FORMATTED_ERRORS` in CMake.

- Is the library thread-safe?

> It provides no internal locking. Serialise all operations on the same link, including calls from receive interrupts and the main loop.

- Can I use isotp-c in a commercial product?

> Yes, subject to the [MIT Licence](https://github.com/SimonCahill/isotp-c/blob/master/LICENSE).
