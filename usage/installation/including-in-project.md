# Including isotp-c in your project

isotp-c has no operating-system or heap dependency. You need a C99 compiler, the library source and headers, and implementations of the three [platform hooks](platform-integration).

## Adding it with CMake

Add isotp-c as a subdirectory and link one of its exported target aliases:

```cmake
add_subdirectory(path/to/isotp-c)
target_link_libraries(my_app PRIVATE simon_cahill::isotp_c)
```

The default build produces a shared library except on MSVC. To build a static library:

```bash
cmake -S . -B build -Disotpc_STATIC_LIBRARY=ON
cmake --build build
```

By default, consumers include the main header directly:

```c
#include <isotp.h>
```

Enable `isotpc_USE_INCLUDE_DIR` if you prefer a staged namespace. Consumers then include `<isotp_c/isotp.h>`.

## Adding it as a Git submodule

From your project's root directory:

```bash
git submodule add https://github.com/SimonCahill/isotp-c.git external/isotp-c
git submodule update --init --recursive
```

Then use the CMake example above with `external/isotp-c`.

## Compiling the sources directly

Add `isotp.c` and the public headers to your build:

```bash
cc -std=c99 -Ipath/to/isotp-c \
   application.c path/to/isotp-c/isotp.c \
   -o application
```

If experimental CAN XL is enabled, compile `isotp_can_xl.c` as well. Define every ABI-affecting `ISO_TP_*` macro consistently for the library and all consumers. The supplied CMake target handles the required public definitions automatically.

## Building with Make

```bash
make all
make USE_STATIC_LIBRARY=ON all
make USE_STATIC_LIBRARY=ON MAX_CAN_FRAME_SIZE=64 all
```

See [Default Configuration](default-configuration) for the complete option mapping.

## PlatformIO

The repository contains `library.json`, so it can be added as a PlatformIO Git dependency:

```ini
lib_deps =
    https://github.com/SimonCahill/isotp-c.git
```

Pin a release tag or commit in reproducible firmware builds.

## Verifying the checkout

Build and run the unit suite:

```bash
cmake -S . -B build-tests \
      -DCMAKE_BUILD_TYPE=Debug \
      -Disotpc_ENABLE_TESTING=ON
cmake --build build-tests
ctest --test-dir build-tests --output-on-failure
```

Compile every integration example with strict warnings:

```bash
cmake -S . -B build-examples -Disotpc_BUILD_EXAMPLES=ON
cmake --build build-examples --target isotpc_examples
```
