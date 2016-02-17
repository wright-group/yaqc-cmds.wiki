The `Hardware` class is the shared type of all instruments addressed by `PyCMDS`. This **DOES NOT** include data acquisition devices such as [[DAQ cards|DAQ]], array detectors, or cameras, or choppers.  It's found in `project.classes.Hardware`.

Current types of hardware include [[OPA]], [[Delay]], [[Monochromators]], and [[ND]].

## Overview

`Hardware` objects contain an instrument and expose that instrument's properties to the rest of `PyCMDS`.

## `Hardware` Usage in `PyCMDS`

### Creation

To initialize a `Hardware` object, you need the following things:
- `control_class`. The instrument-specific class of your hardware.
- `control_arguments`. List passed to your instrument-specific class upon `control.initialize` call.
- `kwarg: address_class`. Default `Address`. Allows you to subclass `project.classes.Address` to make your own hardware-type address class (recommended).
- `kwarg: name`. Default empty string. String - instrument name.  
- `kwarg: initialize_hardware`. Default `True`. Toggles whether `control.initialize(control_arguments)` is called during `Hardware` object creation. If you set this `False` you must manually enqueue `initialize` later on.

### Position

call `hardware.set_position()` and `hardware.get_position()`

### Busy

`hardware.wait_until_still`

## The `Address` Object

## Instrument-Specific Code

Hardware-specific code should be written inside hardware objects. Hardware will be controlled by its type-specific shared code. The shared codebase will handle all initialization, closing, threading and addressing to the rest of `PyCMDS`.

All hardware objects must have the following methods:
- `__init__`
- `initialize`
- `get_position`
- `set_position`
- `is_busy`
- `close`

They must also have the following properties:
- string `native_units`
- `PyCMDS_Object.Number` object `current_position`
- list `exposed`
- `QtCore.QObject` object `gui`










