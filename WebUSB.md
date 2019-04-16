WebUSB is a standard that lets browsers talk to USB devices directly. ProffieOS uses this to let you control and configure the board from a browser. To make WebUSB work, you need:

1. A Proffieboard, WebUSB currently does not work with Teensys
2. ProffieOS 1.312 or later
3. 0.1.7 or later of the [proffieboard-arduino](https://github.com/profezzorn/arduino-proffieboard) plugin.
4. A browser that supports WebUSB, such as Chrome. see here for more information: https://caniuse.com/webusb
5. A USB cable (not charge-only!)

Make sure you select "Serial + Mass Storage + WebUSB" in tools->USB Type before you program the proffieboard.
After that, all you need to do is to plug in the board to a computer or phone and go to a webpage that can control the board, such as: https://profezzorn.github.io/lightsaber-web-bluetooth/app.html

### Troubleshooting

ProffieOS has some code that allows Windows 8.1+ assign the right driver automatically to make WebUSB work.
Unfortunately, that code does not work with Windows 7. so if you're using Windows 7 you have to use zadig to make WebUSB work:

* Run [[Zadig]]
* Select Options->List All Devices
* Select "CDC Data (interface 2)"
* Check that the USB ID is 1209 6668 02
* Select WinUSB (v6.1.7600.16385) as new driver
* Click Replace Driver

If you're having problems with making WebUSB work on Windows 10, it may be because of having used zadig to override the windows defaults for the proffieboard device. If so, this is how you undo zadig overrides: https://github.com/pbatard/libwdi/wiki/FAQ#Help_Zadig_replaced_the_driver_for_the_wrong_device_How_do_I_restore_it
