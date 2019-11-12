A compatible motor driver chip (known to work: LD293D, TI SN754410NE) must be installed in the motor driver IC slot.

**If using Robo66 rev 1.7**: solder a 100uF or larger (suggested range: 100-1000uF) capacitor between 3.3v rail (Pad P6) and ground.

Please refer to the circuit diagram found in the `hardware/robo66 Diagrams` directory.

Power needs to be connected on Pad P5, with Vcc and ground marked on-circuit. If you want to add a power switch, it is recommended you do so between the positive voltage source and the board here.

From there motors can be connected directly across pads P4 and P3.

P10 is required to ve pulled to ground for safeboot in normal operating, and P1, P6 and ground are required when performing a physical reflash of the software - so it is suggested that these are placed in such a way that they are still accessible.