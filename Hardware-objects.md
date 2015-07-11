Hardware-specific code should be written inside hardware objects. Hardware will be controlled by its type-specific shared code. The shared codebase will handle all initialization, closing, threading and addressing to the rest of `PyCMDS`.

All hardware objects must have the following methods:
- `__init__`
- `close`
- `get_position`
- `set_position`

In addition all hardware objects must own the following objects:
- `busy` (boolean)