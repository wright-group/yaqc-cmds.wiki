There are several built-in thread-safe classes in PyCMDS. Throughout PyCMDS, these classes are imported in bulk using `import project.classes.py as pc`. There are two major categories of these objects: GUI objects and Hardware objects. GUI objects are all instances of the PyCMDS_Object class with special functionality to make it possible to interface with a GUI. Each has associated properties that the GUI setup code can interpret and use to create sensible user interfaces. The Hardware objects are used to manage the hardware, queues of thread tasks, etc. These sometiems communicate directly to the modules, hardware, and the user through the GUI objects.

### Mutex: The 'everything else' Class
The Mutex class is a basic thread-safe class and is used when none of the other classes fit (e.g. for very simple objects). Mutex can wrap any python object. It is initialized with `my_object = pc.Mutex()` and uses write() and read() to record and retrieve the object. It also has a `wait_for_update()` routine that waits for the value to change or 5 seconds, whichever is longer.

### Value: Mutex's Lame Cousin
Value is basically identical to Mutex except it does not have the `wait_for_update()` routine. Otherwise, it functions identically.

## GUI Objects
The GUI objects are all based on the PyCMDS_Object class. These classes all have their own `give_control(widget)` routine. This routine activates the widget and the interaction between the widget and the variable. More could be said here, but I don't really understand the details.

### PyCMDS_Object
PyCMDS_Object is a class for designing thread-safe objects for building a GUI. This object should only be used to create new GUI-compatible thread-safe objects. It contains the following default commands:  
`read()`: Returns the value of the object  
`write(foo)`: Writes `foo` as the value of the object
`get_saved()`: If there is an ini file, writes the value recorded in the ini file to the object and returns it.
`save()`: If there is an ini file, Write the current value to the ini file.
`set_disabled(disabled)`: If the object has a widget, disables it. Also sets self.disabled to bool(disabled).
`set_tool_tip`(tool_tip)`: Sets the widget's tooltip to tool_tip.

### Subclasses: Bool, String, Filepath, Number, NumberLimits, Combo
*Bool: A simple boolean.  
*String: A simple string.  
*FilePath: A string used as a file path. Has a 'give_button' routine. **Blaise**  
*Number: A number with units. Uses  Has several different routines to handle unit conversions, passing the unit options to a Combo object, etc. **Blaise**, what are `associate` and `_set_limits()`?
*NumberLimits: The limits on a Number object. Units cannot change. Not appropriate for a GUI object, only for back-end use.  
*Combo: The object for a drop-down menu. Initialized with a list: `Combo(allowed_values)`  

## Hardware Objects
*Busy: A boolean used to indicate of a piece of hardware is not ready to accept a new command/is currently moving.
*Address: Used to store the method of addressing the hardware. Initialized by Address(*hardware_obj*, *enqueued_obj*, *busy_obj*, name, *ctrl_class*). Special class objects are indicated by the *italics*
