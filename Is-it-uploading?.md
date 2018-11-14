When you upload to a teensy, you should get a small pop-up window with a progress bar that moves as the program is uploaded.

If you have a proffieboard, there is no popup. Instead the progress of the upload is shown in the same window as compile errors, in the bottom section of the Arduino program. There are a couple of stages, and each one can fail.

First, if a serial port attached to a proffieboard is detected, it will signal the board to reboot into bootloader mode.  This doesn't always work properly, and the port may need to be configured manually in Tools->Port. Note that the correct port will say "butterfly", not "proffieboard". Note that on Windows 7, a special driver is needed for the port to work.

While the code is waiting for the board to reboot into bootloader mode, it will write out the numbers 1 to 10, once per second. If it gets to 10 without finding the bootloader it just gives up. If that happens, press BOOT+RESET on the board and it upload again, this time it should work.

Once the bootloader is found, it will start uploading, which will take ~30 seconds or so.
During the upload, progress bars will be printed. Unfortunately the arduino program doesn't handle this well, so it doesn't automatically scroll down to show you the progress. You can make the window bigger or scroll down manually to see how it's doing. What you should see is a bunch of lines that look like this:

`Download  [=======                            ]   30%        123128 bytes`

Once it gets to 100%, the board will reboot and your upload will have completed successfully.

If you get this message instead:
"cannot open dfu device 0483:df11", it means that it found the bootloader, but it can't talk to it. On windows, that usually means that you need to run [[zadig]] to install the right driver for the STM32 BOOTLOADER. On Linux, it means that you need to install the right udev rules.

If you get this message "Please select a Port before Upload", but there are no ports to choose from. Please try installing Arduino 1.8.6 or earlier.

See also: [[USB Connection Issues]]