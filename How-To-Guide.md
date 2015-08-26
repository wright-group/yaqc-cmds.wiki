This page is an introductory how-to guide to modifying PyCMDS. As development of the software continues, we will continue to update this page.

# How-To Guide

## Make Your Own Modules

This section will include information on the requirements of Modules. Typically, you will use a template and modify the inner acquisition loop, but often, more complicated functionality is ideal, such as on-the-fly decision making. More details to follow.

## Make Your Own Thread-safe objects

PyCMDS takes advantage of modern multi-core processors by simultaneously using multiple processing threads. However, this can create problems for reading and writing shared variables between the threads, necessitating the creation of thread-safe objects. All objects that can be read or written by different hardware or that interact between .... I'm not sure really. Blaise needs to check this to give good examples.

Because of this requirement, there are several pre-structured [[thread-safe object classes|Classes.py]] in PyCMDS. Some of them (Bool, Combo, Filepath, NumberLimits, Number, and String) have special support for UI interactions while others (Mutex, Busy, Address, Enqueued, Q, and Hardware) are designed for back-end communication between the hardware and modules. Of these, the Mutex class is completely general and with no special functionality. If you need a thread-safe object and none of the other classes will work, use Mutex.

project.classes.py contains a Mutex class in the hardware section. Any python object can be made a Mutex object by wrapping it in the Mutex class. The convention in PyCMDS is as follows: 

    import project.class as pc
    my_object = pc.Mutex(chicken_and_foo)
    my_object.write(peas_and_foo)
    copy_of_foo = my_object.read()
Initialization of the Mutex object is optional. If no value is given, the value will be set as `None`.

## Make Your Own Sandwich

Seriously. Stop eating mine.

## Set Up New Hardware

This is currently beyond my knowledge. This will be updated in the future. It should include an ordered list of steps. More details can be found in [[Hardware|Hardware]]