## Prerequisites
- Ensure that you have the Arduino IDE installed
- Follow the Arduino core for ESP8266 [install guide](https://github.com/esp8266/Arduino#installing-with-boards-manager)
- Use the _Libraries Manager_ in the Arduino IDE (Navigating to Sketch -> Include Library -> Manage Libraries...), install the **WebSockets** library by **Markus Sattler** ([GitHub link](https://github.com/Links2004/arduinoWebSockets) for those inclined to check)

## RoboPad Core installation
The [RoboPad Core](https://github.com/Blayzeing/robo-pad/tree/master/Firmware/robopad-core) currently must manually be placed in your Arduino libraries directory (At some point this might change) - check back with the respository as each time the core is updated, you may need to replace it.

## Use
RoboPad classess are now accessed through the inclusion of "RoboPadCore.h" or individual core libraries.