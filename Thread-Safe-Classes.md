There are several built-in thread-safe classes in PyCMDS. Throughout PyCMDS, these classes are imported in bulk using `import project.classes.py as pc`. There are two major categories of these objects: GUI objects and Hardware objects. GUI objects are all instances of the PyCMDS_Object class with special functionality to make it possible to interface with a GUI. Each has associated properties that the GUI setup code can interpret and use to create sensible user interfaces. The Hardware objects are used to manage the hardware, queues of thread tasks, etc. These sometiems communicate directly to the modules, hardware, and the user through the GUI objects.

### Mutex: The 'everything else' Class
The Mutex class is the most basic thread-safe class and is used when none of the other classes fit (e.g. for very simple objects). Mutex can wrap any python object. It is initialized with `my_object = pc.Mutex()` and uses write() and read() to record and retrieve the object.

## GUI Objects

### PyCMDS_Object


## Hardware Objects