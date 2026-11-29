# LwEVT — Lightweight event manager for embedded systems

[![Build & Test](https://github.com/MaJerle/lwevt/actions/workflows/build-and-test.yml/badge.svg?branch=develop)](https://github.com/MaJerle/lwevt/actions/workflows/build-and-test.yml)
[![Release](https://img.shields.io/github/v/release/MaJerle/lwevt)](https://github.com/MaJerle/lwevt/releases)
[![PlatformIO Registry](https://badges.registry.platformio.org/packages/majerle/library/LwEVT.svg)](https://registry.platformio.org/libraries/majerle/LwEVT)
[![License: MIT](https://img.shields.io/github/license/MaJerle/lwevt)](LICENSE)
[![Documentation](https://img.shields.io/badge/docs-docs.majerle.eu-blue)](https://docs.majerle.eu/projects/lwevt/)

LwEVT is a simple, platform independent event manager for embedded systems, written in C11.
It lets application modules send events to each other without knowing who listens: the application defines its own event types,
each with optional data, and every dispatched event is delivered to all registered listener callbacks.

**[📖 Documentation](https://docs.majerle.eu/projects/lwevt/)** · **[Changelog](CHANGELOG.md)** · **[Releases](https://github.com/MaJerle/lwevt/releases)**

## Features

- Written in C (C11), compatible with `stdint.h` data types
- Platform independent, no architecture specific code
- Flexible for application defined event types and associated data
- Dispatches an event to all registered listener callbacks, with a configurable maximum listener count
- Prevents registering the same listener callback twice
- Supports multiple independent event handles, not limited to a single default handle
- Easy to use and maintain
- User friendly MIT license

## Quick start

Define the event types in `lwevt_types.h`. Basic types carry no data, extended types carry a data structure:

```c
/* lwevt_types.h - no include guards */
LWEVT_TYPE_BASIC(LWEVT_TYPE_MY_BASIC_1)
LWEVT_TYPE_EXT(LWEVT_TYPE_MY_EXT_1, struct { int par1; int par2; } ext1)
```

Register listeners and dispatch events:

```c
#include <stdio.h>
#include "lwevt/lwevt.h"

/* Listener, called for every dispatched event */
static void
prv_evt_fn(lwevt_t* e) {
    switch (e->type) {
        case LWEVT_TYPE_MY_BASIC_1:
            printf("Basic event - no data\r\n");
            break;
        case LWEVT_TYPE_MY_EXT_1:
            printf("Extended event - par1: %d, par2: %d\r\n", e->msg.ext1.par1, e->msg.ext1.par2);
            break;
        default:
            break;
    }
}

int
main(void) {
    lwevt_t* evt;

    lwevt_init();               /* Call once in the application */
    lwevt_register(prv_evt_fn); /* Add a listener */

    /* Dispatch basic event */
    lwevt_dispatch(LWEVT_TYPE_MY_BASIC_1);

    /* Fill event data and dispatch extended event */
    evt = lwevt_get_handle();
    evt->msg.ext1.par1 = 10;
    evt->msg.ext1.par2 = 12;
    lwevt_dispatch(LWEVT_TYPE_MY_EXT_1);
    return 0;
}
```

More examples are in [examples](examples) and in the [documentation](https://docs.majerle.eu/projects/lwevt/).

## Configuration

The library uses two user files, both must be on the include path:

- `lwevt_types.h`: list of event types, copy [lwevt_types_template.h](lwevt/src/include/lwevt/lwevt_types_template.h) and rename it
- `lwevt_opts.h`: settings such as maximum number of listeners, copy [lwevt_opts_template.h](lwevt/src/include/lwevt/lwevt_opts_template.h), rename it
  and override the defaults listed in [lwevt_opt.h](lwevt/src/include/lwevt/lwevt_opt.h)

See _Getting started_ in the [documentation](https://docs.majerle.eu/projects/lwevt/) for details.

## Add to your project

### CMake

```cmake
set(LWEVT_TYPES_FILE ${CMAKE_CURRENT_LIST_DIR}/lwevt_types.h)
set(LWEVT_OPTS_FILE ${CMAKE_CURRENT_LIST_DIR}/lwevt_opts.h) # Optional, default options are used otherwise
add_subdirectory(path/to/lwevt/lwevt)
target_link_libraries(${PROJECT_NAME} PRIVATE lwevt)
```

Optional compiler options and definitions can be set with `LWEVT_COMPILE_OPTIONS` and `LWEVT_COMPILE_DEFINITIONS`, see [lwevt/library.cmake](lwevt/library.cmake).

### Any other build system

1. Copy the `lwevt` folder to your project
2. Add `lwevt/src/include` to the include path
3. Add the source files from `lwevt/src/lwevt/` to the build
4. Create `lwevt_types.h` and `lwevt_opts.h` in a folder on the include path (see [Configuration](#configuration))

### PlatformIO

LwEVT is available in the [PlatformIO Registry](https://registry.platformio.org/libraries/majerle/LwEVT). Add it to your `platformio.ini`:

```ini
lib_deps =
    majerle/LwEVT
```

## Contribute

Fresh contributions are always welcome. Simple instructions to proceed:

1. Fork Github repository
2. Follow [C style & coding rules](https://github.com/MaJerle/c-code-style) and use `clang-format` to format the code
3. Create a pull request to `develop` branch with new features or bug fixes

Alternatively you may:

1. Report a bug
2. Ask for a feature request

## License

LwEVT is released under the [MIT license](LICENSE).
