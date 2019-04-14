WebUSB is a standard that lets browsers talk to USB devices directly. ProffieOS uses this to let you control and configure the board from a browser. To make WebUSB work, you need:

1. A Proffieboard, WebUSB currently does not work with Teensys
2. ProffieOS 1.312 or later
3. 0.1.7 or later of the [proffieboard-arduino](https://github.com/profezzorn/arduino-proffieboard) plugin.
4. A browser that supports WebUSB, such as Chrome. see here for more information: https://caniuse.com/webusb
5. A USB cable (not charge-only!)

Make sure you select "Serial + Mass Storage + WebUSB" in tools->USB Type before you program the proffieboard.
After that, all you need to do is to plug in the board to a computer or phone and go to a webpage that can control the board, such as: https://profezzorn.github.io/lightsaber-web-bluetooth/app.html
