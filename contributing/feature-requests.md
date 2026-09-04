# Feature requests

Before opening a request, search the [existing issues](https://github.com/SimonCahill/isotp-c/issues) and review the [Roadmap](roadmap).

## Describe the use case

Please explain:

- The problem your application needs to solve
- Target hardware, CAN controller, and memory/timing constraints
- Whether it concerns Classical CAN, CAN FD, or experimental CAN XL
- Desired public API and build-time behavior
- Relevant ISO 15765-2 requirements or other specifications
- Backwards-compatibility implications
- Alternatives or application-level workarounds considered

Concrete use cases are more helpful than a proposed implementation alone. Features should preserve platform independence and avoid mandatory heap or operating-system dependencies.

## Contributing an implementation

Pull requests should include tests and update the README, wiki, examples, or Doxygen comments when user-visible behavior changes. Before submitting, run:

```bash
cmake -S . -B build-tests \
      -DCMAKE_BUILD_TYPE=Debug \
      -Disotpc_ENABLE_TESTING=ON
cmake --build build-tests
ctest --test-dir build-tests --output-on-failure

cmake -S . -B build-examples -Disotpc_BUILD_EXAMPLES=ON
cmake --build build-examples --target isotpc_examples
```

[Create a feature request](https://github.com/SimonCahill/isotp-c/issues/new) or [open a pull request](https://github.com/SimonCahill/isotp-c/pulls).
