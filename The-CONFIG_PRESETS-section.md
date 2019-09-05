The main purpose of the CONFIG_PRESETS section, is to define the blades[] array. However, the blades[] array contains pointers to the presets[] array(s), so we must also define those in this section. It is also possible to put custom led structs, style aliases and other such things in this section.

First, let's explain what an array is: It is a repeated list of data. The general format of an array is something like:

    TYPE NAME[] = { first_entry, second_entry, third_entry };

The TYPE specifies what kind of data goes in each entry. For the blades[] array, the type is BladeConfig, and for the presets[] array, the type is Preset.

A BladeConfig looks something like this:

    {
      0,  // blade id resistance
      blade definitions,   // NUM_BLADES specifies how many blade definitions there are
      CONFIGARRAY(presets),
    }

If there are multiple BladeConfigs, ProffieOS will measure the resistance between the blade data pin and GND and . use the BladeConfig that has the closest blade ID. This decides what blade definitions and config arrays to use.

Each blade definition should use one of the following: (click for more info)

* [[WS281XBladePtr]] - new style pixel blade definition
* [[WS2811BladePtr]] - old style pixel blade definition
* [[SimpleBladePtr]] - blade for single LEDs and LED stars
* [[StringBladePtr]] - blade for old-fashioned 6-segment blades (or more with external FETs)
* [[SubBlade]] - A blade from a sub-section of a pixel string
* [[SubBladeReverse]] - Like subblade, but reverses indexing for zig-zag blades
* [[FASTLEDBladePtr]] - EXPERIMENTAL, used for dotstar blades

The Preset array is made up for Presets, each Preset looks something like this:

    {
      "fontdir",
      "tracks/track.wav",
      style definition, // NUM_BLADES specifies how many style definitions there are
      "description",
    }

The "fontdir" is a directory on the SD card that contains the sound font for this preset.
The track string, points to to a filename on the SD card that can be played in the background.
The style definitions specify what the blade will DO. There is one style definition for each blade.
The description is used to identify this preset, it is printed out in the serial monitor, shown on the OLED display and used in the WebUSB/BLE app.

Note that that there can be multiple preset arrays, and the name of the preset array is not important, as long as the blade array uses the right name. Example:

    Presets p1[] = {
      {"font1", "track1.wav", StyleNormalPtr<BLUE, WHITE, 800, 300>(), "blue preset"}
    };
    Presets p2[] = {
      {"font2", "track2.wav", StyleNormalPtr<RED, WHITE, 800, 300>(), "red preset"}
    };   

    BladesConfig blades[] = {
      { 5000,
        WS2811BladePtr<144, WS2811_ACTUALLY_800kHz | WS2811_GRB>(),
        CONFIGARRAY(p1)
      },
      { 10000,
        WS2811BladePtr<144, WS2811_ACTUALLY_800kHz | WS2811_GRB>(),
        CONFIGARRAY(p2)
      }
    };

In this example, the blade ID is used to select between the red and blue presets.  Also note that spaces and newlines are basically ignored, so we are free to write the configuration on one line or many lines as we please.

I won't go into all the possible ways to write a style definition here, but I will explain how the syntax works in general. First of all, the style definition needs to be a pointer to a style factory. The easiest way to create a pointer to a style factory is to use StylePtr. StylePtr is a templated function that takes a template, creates an instance of it and returns a pointer to that instance. If none of that makes sense to you don't worry, all you need to do is that StylePtr looks like this:

    StylePtr<COLOR>()

And COLOR is the interesting part which defines how the blade will behave. There are a lot of possibilities for the COLOR should work. However, in general, the COLOR is either the name of a color, or a style template. Style templates look like this:

    StyleTemplate<Argument1, Argument2, Argument3>

Where "StyleTemplate" is the name of the template. Note that the < and > work like parenthesis, and are not to be interpreted as "less/greater than". The arguments can be either numbers, colors or other templates. Each template will have a list of arguments it expects.  Perhaps the simplest one is the Rgb template:

    Rgb<R, G, B>

The Rgb template takes three numbers between 0 and 255 and returns the corresponding rgb color. Since none of the three arguments can be other templates, Rgb templates will never grow complicated. Other templates however, can become long and unwieldy because of the nesting of templates. For this reason it's probably best to use the [style editor][https://fredrik.hubbe.net/lightsaber/style_editor.html] to create definitions.

