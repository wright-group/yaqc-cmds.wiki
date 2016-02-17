Introduction
============

PyCMDS is a program written for Wright group data acquisition. Its design is inspired by Python, PyQT, and previous data acquisition softwares in the Wright group: COLORS (COntrol for LOts of Research in Spectroscopy) by Schuyler Kain and ps control by Kent Meyer.

PyCMDS is based around three major design principles. These are:

1.  Object orientation

2.  Threading

3.  Emergent behavior

PyCMDS is meant to be a development platform of sorts as well. PyCMDS focuses on simplifying development for the three main ‘pillars’:

1.  Hardware

2.  DAQ

3.  Modules

These will be discussed more in their own sections.

Hardware
========

Each `driver` object needs to have a series of hooks for PyCMDS to grab. The following is a minimum viable `Driver` and `GUI` class for PyCMDS.

OPAs
----

### OPA800

### TOPAS-C

TOPAS API error codes

| Code | Meaning                                              |
|:-----|:-----------------------------------------------------|
| 0    | No error                                             |
| 1    | Unknown error                                        |
| 2    | No TOPAS USB devices found                           |
| 3    | Invalid device instance                              |
| 4    | Invalid device index                                 |
| 5    | Buffer too small                                     |
| 6    | Failed to get TOPAS USB serial number                |
| 7    | Device already opened                                |
| 8    | Device failed to open                                |
| 9    | USB communication channel failed to open             |
| 10   | USB read error                                       |
| 11   | Motor configuration failed to load                   |
| 12   | Configuration file doesn’t match board configuration |
| 13   | Transmission of parameters failed                    |
| 14   | Device with this serial number not found             |
| 15   | Invalid interface card type                          |
| 16   | Device has not been opened                           |
| 17   | USB command failed to receive response               |
| 18   | Wavelength cannot be set                             |
| 19   | Invalid motor index                                  |
| 20   | Function is not supported by LPT card                |
| 21   | Invalid stage code                                   |
| 22   | Invalid stage code                                   |
| 23   | Tuning curve file failed to load                     |
| 24   | Tuning curve file read error                         |
| 25   | Wrong tuning curve file version                      |
| 26   | Wrong tuning curve type                              |
| 27   | Invalid number of motors                             |
| 28   | Invalid number of interactions                       |
| 29   | OPA type mismatch                                    |
| 30   | Invalid wavelength                                   |
| 31   | Invalid grating motor index in OPA tuning file       |
| 32   | Tuning curve type mismatch                           |
| 33   | Configuration file not found                         |
| 34   | Invalid wavelength for this combination              |

The TOPAS-C units have DRM which lock them in software to only support certain tuning interactions. This means that to do certain operations (sum frequency signal, fourth harmonic idler etc) we need to let the TOPAS drivers know that we are ’allowed’ to do such interactions using special keys.

The TOPAS motors do not have encoders and need to be homed periodically. The Light Conversion motor homing procedure is as follows:

1.  Send the motor to the left reference switch.

2.  Send the motor to 400 steps away from left reference switch.

3.  Go to the left reference switch again, but at half speed.

4.  Send the motor to 400 steps away from the left reference switch.

5.  Tell the driver to call the current motor position zero steps.

Delays
------

In addition to the attributes and methods shared by all drivers, delay-type drivers must posses the following:

**Methods:**

1.  `set_zero(zero)`

**Attributes:**

1.  `zero_position` (`pc.Number`)

Newport SMC100
--------------

Thorlabs LTS300
---------------

Aerotech 101SMC2EN
------------------

Step size about 1 micron. Resolution as a delay stage about 5 fs.

Serial number: 108022

Motor model number: 101SMC2EN

Motor type: Dynacron

Controller model number: DM4005-P-A-60-F5

DAQ
===

NI PCI-6251
-----------

NI PCI-6251

Matt’s InGaAs array
-------------------

Modules
=======

Thin gui..
