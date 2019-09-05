WS281XBladePtr can have up to 10 arguments, but only the first three are required.

    WS281XBladePtr<leds, data_pin, byteorder, power_pins, pin_class, frequency, reset_us, t1h, t0h>

* leds - number of leds in this pixel string, must be less or equal to maxLedsPerSrtring
* data_pin - pin to output ws281x data
* byte_order - specifies in which orders the colors are sent to the pixels
* power_pins - which pads powers the string, defaults to PowerPINS<bladePowerPin1, bladePowerPin2, bladePowerPin3>
* pin_class - This is the driver class, defaults to DefaultPinClass
* frequency - data rate, defaults to 800000
* reset_us - how many us is needed to reset the pixels, defaults to 300
* t1h - how long to keep the signal high for a 1, note that this is is always out of 1200, even if the frequency changes, defaults to 394
* t0h - how long to keep the signal high for a 0, defaults to 894
