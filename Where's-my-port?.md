If the Proffieboard Port doesn't show up in Arduino->Tools->Port, don't worry, most of the time you just need to press BOOT+RESET and hit upload. After the board is programmed, the port will show up again.

If programming works, but the port still doesn't show up, it's possible that you you need to install a driver.
If you're on a Mac, you may need to upgrade to a later version of OSX.
On linux, make sure you have the udev rules installed. See [[Proffieboard Setup]]
If you're on Windows 7, follow the usb serial driver instructions here: [[Proffieboard Setup]]
On Windows 10, it *should* just work.

If it still doesn't work, it's possible that some other software has messed things up, or perhaps you used zadig incorrectly and changed the driver for the Proffieboard serial device. Here is how you check what driver is used on Windows 10:

* Go to Settings->Devices
* Scroll down and click on "Devices and printers"
* In the "Unspecified" category, find "Proffieboard".  (If it's not there, go back and program the board first.)
* Double-click the proffieboard device.
* Select the "Hardware" tab.
* You should see a list of device functions, which should contain "USB Composite Device" and "USB Serial Device"
* Double-click the "USB Serial Device"
* Select the Driver tab
* Click "Driver Details"
* It should say "C:\WINDOWS\system32\DRIVERS\usbser.sys"

It's possible that usbser.sys lives in a different location, and that's probably fine.
However, if you see "winusb.sys" or some completely different driver, you probably need to use zadig to fix it.
Here is how:

* Run [[Zadig]]
* Select Options->List All Devices
* Select "Serial (Interface 0)"
* Check that the USB ID is 1209 6668 00
* On the right side of the orange arrow, select "USB Serial (CDC)"
* Click "Replace Driver"

Port should show up now.
