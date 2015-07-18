The `Hardware` class is the shared type of all instruments addressed by `PyCMDS`. It's found in `project.classes.Hardware`.

__Overview__

`Hardware` objects contain an instrument and expose that instrument's properties to the rest of `PyCMDS`. 

__Instrument-Specific Code__

Hardware-specific code should be written inside hardware objects. Hardware will be controlled by its type-specific shared code. The shared codebase will handle all initialization, closing, threading and addressing to the rest of `PyCMDS`.

All hardware objects must have the following methods:
- `__init__`
- `close`
- `get_position`
- `set_position`
- `is_busy`

__The Address Object__

__Communicating with Hardware__





