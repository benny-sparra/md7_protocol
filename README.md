# md7_protocol

The MD-7 inter-board UART protocol — **one header, three firmwares**.

```
include/md7_protocol.h
```

## Why this exists

Each board used to carry its own copy:

| Board | Project | Old file | Commands |
|---|---|---|---|
| A | `lvgl_test` | `main/core/cmd_protocol.h` | 113 (master) |
| B | `esp_stock_idf_foc` | `main/core/cmd_protocol.h` | 35 |
| C | `ml_synth_sampler_example` | `main/core/uart_protocol_slave.h` | 93 |
| C | `ml_synth_sampler_example` | `main/core/cmd_protocol.h` | 46 — **dead**, included by nothing |

All four agreed on every shared `CMD_*` value, but the drift had already
produced two opcode collisions and a parameter-ID split (see
`include/md7_protocol.h` for both write-ups). Editing the protocol meant
editing three files in three git repositories and hoping.

## How a project consumes it

The component lives in this sibling directory and each project's
`CMakeLists.txt` points at it **before** `project()`:

```cmake
list(APPEND EXTRA_COMPONENT_DIRS "${CMAKE_CURRENT_LIST_DIR}/../md7_protocol")
```

then any file just includes it:

```c
#include "md7_protocol.h"
```

There is no copy step and no generated file: editing
`include/md7_protocol.h` changes what all three boards build.

## Consequence worth knowing

The three projects are separate repositories, and Boards B and C now need
this directory checked out beside them to build. If it is missing the build
stops with an explicit message. Keep `~/VS_Workspace/{lvgl_test,
esp_stock_idf_foc, ml_synth_sampler_example, md7_protocol}` as siblings, or
adjust the `EXTRA_COMPONENT_DIRS` line.

## Adding a command

1. `grep` the new opcode value in `include/md7_protocol.h` first — opcodes
   are 8-bit and the file already uses most of the low range.
2. Put the direction in the comment (`Board A→C`, `C→A`, …). A reader on
   Board B must be able to tell at a glance whether the command is theirs.
3. Rebuild all three boards; they all see the change at once.
