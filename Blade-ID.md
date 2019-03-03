So you know that first number in the blade configuration?
Do you know what it's for?
It's the BLADE ID.

When ProffieOS starts, it measures the resistance between the Blade ID pin (which is usually the same as the neopixel data pin for the first blade) and GND. It then finds the entry in the blades table with the closest first number, and then it uses that entry until you turn it off.

So how do you use this?
Well, the idea is that if you have multiple blades, you can place a resistor between the data pin and GND, and proffieOS can use that resistor to identify which blade is connected. In the simplest possible case, this could be used to support WS2811 blades of different lengths, but it's also possible to support entirely different types of blades, assuming your blade connector has enough pins.

Note that the Blade ID resistor is different from the in-line resistor normally used for WS2811 blades. The resistors are also different sizes. The in-line resistor should be 150-470 ohms, but the blade ID resistor should be somewhere in the 2k to 100k range. Any lower may interfere with the WS2811 data.

The V1 electronics is still one of the best pictures for showing how this can work: [[https://fredrik.hubbe.net/lightsaber/electronics.html]]