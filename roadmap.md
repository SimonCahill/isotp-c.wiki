# Roadmap

isotp-c is maintained as a small, portable ISO-TP implementation. Current development is guided by these priorities:

- Preserve a platform-independent C99 core with no heap or operating-system dependency
- Maintain robust Classical CAN and CAN FD behavior across supported frame sizes
- Keep optional functionality removable at compile time for constrained targets
- Improve tests, fuzzing coverage, examples, diagnostics, and API documentation
- Evaluate the experimental CAN XL extension without presenting it as standardized ISO-TP behavior
- Avoid unnecessary API and ABI changes for existing integrations

There is no fixed release schedule. Work is tracked through [GitHub issues](https://github.com/SimonCahill/isotp-c/issues) and [pull requests](https://github.com/SimonCahill/isotp-c/pulls). Released versions are available on the [Releases page](https://github.com/SimonCahill/isotp-c/releases).
