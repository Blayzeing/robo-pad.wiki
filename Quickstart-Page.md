## Hardware Assembly Quickstart
<center><img src="https://raw.githubusercontent.com/Blayzeing/robo-pad/master/Hardware/Robo66%20Diagrams/Robo66-Practical-Diagram.png" alt="Hardware Diagram" width="60%"></center>

Please refer to the [Hardware Assembly Guide](https://github.com/Blayzeing/robo-pad/wiki/Hardware-Assembly).

## Software Quickstart
The Robo66 comes with the latest version of the [default build](https://github.com/Blayzeing/robo-pad/tree/master/Firmware/RoboPad) of the RoboPad firmware installed, which has access to a simple tank-drive control scheme and a single-stick style scheme with a slider that controls the [PWM](https://en.wikipedia.org/wiki/Pulse-width_modulation) signal strength output from GPIO16 (P10). On top of this, an "updater" page is given within which new firmware can be uploaded in the form of compiled robo66-compatible sketches.

Upon powering up the device using the default RoboPad firmware it will create a network named "Robo-Pad" with the password "roboteers". Once connected, you will be able to navigate to the robo66's internally hosted webpage at `192.168.4.1`. If running on a phone, you may need to disable mobile data. The suggested mobile web-browser to use is Firefox as it does not automatically scroll upon a long downward drag, an action that is required in the RoboPad web controls.

If you wish do work on development or build your own modified version of the RoboPad firmware, please check out the [Arduino IDE Configuration guide](https://github.com/Blayzeing/robo-pad/wiki/Arduino-IDE-Configuration). If you feel happy with the layout of the code feel free to have a browse of our [raised issues](https://github.com/Blayzeing/robo-pad/issues) or message [@Blayzeing](https://github.com/Blayzeing) to discuss future plans and where you can help if you want to get involved. This project is slowly growing and we hope to have a fully-featured and easy-to-use set of tools by the end of it.