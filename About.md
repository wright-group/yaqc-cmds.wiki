PyCMDS is built around PyQT4. QT is a powerful

Design principles:
* Very object oriented. Objects are convenient containers for properties and methods
* threaded hardware control
* Emergent
* Heavy lifting is done by shared general purpose objects

Three pillers:
Hardwares
DAQ
Modules

CS concepts:
Threading:
* PyCMDS has many tasks that are time intensive, require high responsivity, but don't require a high CPU load. The solution to this problem is mulithreading. Each hardware has it's own thread and the 
* Threading is inherently asynchronous. Communication between threads is not trivial, but in our application, it is critical. PyCMDS has been built from the ground up around queue and mutex objects. A queue is a simple FIFO list of operations. Commands are queued by any thread and the thread that executes those commands does them one at a time. Mutex objects allow one thread to block access to an object, forcing any other thread to wait for access to that variable. 

PyCMDS_Objects:
* Has a Q class that functions as a queue. You can add things to the Q with <Q object>.push('method',[inputs])
* There are several different default PyCMDS mutex objects. Each of these objects are used all over PyCMDS, but are particularly useful for the UI:
* * Bool
* * Combo
* * Filepath
* * Number
* * String
* * Mutex (basic object)
* * Busy (uses a wait condition to watch busy. Checks Busy every time Busy is written, so no waiting for a loop to run.)

THREADING TAKEAWAYS:
* You _cannot_ safely manipulate objects living in other threads:
* * You will lock your threads together (thus defeating the whole idea of threading) - or -
* * You will corrupt your objects if multiple threads write simultaneously.
* Use Mutex objects that need to be read by other threads
* Structure of Q objects requires passing exactly one list as argument to the method you are calling. Methods that are called through dequeuing must have exactly one argument which will be a this list. The list can contain anything you wish.
* Slow operations *should not* happen in the main thread.
* * If you don't know what thread you are writing code within, you are probably writing in the main thread.
* * The main thread is responsible for user interface updates and inputs like button pushes.
* * If you must write in the main thread, call g.app.read().processEvents() as often as possible.
* * It is relatively easy to create your own thread writing the PyCMDS objects.

UI - programatic gui creation:
* Unlike LabVIEW, PyQT4 doesn't offer a huge number of pre-prepared gui elements.
* * This is less convenient when building an instrument control panel. 
* * Opportunity: design interface widgets that work how they should.


PRACTICAL DEVELOPMENT CONSIDERATIONS:
Main thread: contains main, DAQ, Panel, and Modules. Also HW.py - > Hardware
Thread communication layer: Q, Busy, Exposed, Recorded, Position, Destination, Offset
Worker thread: Address, (hardware specific thread containing object and Advanced GUI)

Hardware:
* Need certain hooks:
busy
exposed
recorded (to .data files)
current postiion
native units
offset
set position
etc.
* Most are PyCMDS objects
* Write the code that will exictue inside of a worker thread (may be a problem with certain individual packages, we can address individually)

DAQ:
both systesm currently have a NI-PCI-6251
16 bit
8 analog channels via breakout box
1MS/s (multichannel)

Huge potential parameter space. :/
The DAQ has been seperated into three 'timescales':
Sample
* Can collect 900 analog readings for every shot.
* Each channel and chopper processed into one value per shot.
* processing methods include average, min, max, etc.
Shot
* very lightweight modules used to process shots into a single recorded value.
* Shots can be easily recorded for any scan.
Value
* One value is recorded for each pixel for each channel. Shots processing modules are used to get from the shots level to the values level.

MODULES:
* Gui presents controls for a user to manipulate
* use pushes the "Go" button
* gui_launch_scan medthod gets called, module then uses scan() to construct the scan.
* scan passes information onto address which lives 
Built in modules:
Scan (arbitrary n-dimensional scan module, not complete)
tune test
motertune
zerotune (coming soon)
OPA800 tune (coming soon)
TOPAS tune (coming soon)


