## Note
- **If using Robo66 rev 1.7**: solder a 100uF or larger (suggested range: 100-1000uF) capacitor between 3.3v rail (Pad P9) and ground.
- A compatible motor driver chip (known to work: LD293D, TI SN754410NE) must be installed in the motor driver IC slot.

## Assembly
<center><img src="https://raw.githubusercontent.com/Blayzeing/robo-pad/master/Hardware/Robo66%20Diagrams/Robo66-Practical-Diagram.png" alt="Hardware Diagram" width="60%"></center>

Please refer to the [circuit diagram](https://github.com/Blayzeing/robo-pad/blob/master/Hardware/Robo66%20Diagrams/Robo66-rev1.7-circuit-diagram.pdf) and [practical diagram](https://github.com/Blayzeing/robo-pad/blob/master/Hardware/Robo66%20Diagrams/Robo66-Practical-Diagram.png) found in the "[hardware/robo66 Diagrams](https://github.com/Blayzeing/robo-pad/tree/master/Hardware/Robo66%20Diagrams)" directory.

Power (6-18v, recommended 2S lipo) needs to be connected on Pad P5, with Vcc and ground marked on-circuit. If you want to add a power switch, it is recommended you do so between the positive voltage source and the board here.

From there motors can be connected directly across pads P4 and P3.

## Pin Modes
P10 is required to be pulled to ground for safeboot in normal operating, and P1, P6 and ground are required when performing a physical reflash of the software - so it is suggested that these are placed in such a way that they are still accessible.