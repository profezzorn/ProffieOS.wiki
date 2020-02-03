The main purpose of the CONFIG_PRESETS section, is to define the blades[] array. However, the blades[] array contains pointers to the presets[] array(s), so we must also define those in this section. It is also possible to put custom LED structs, style aliases and other such things in this section.

First, let's explain what an array is: It is a repeated list of data. The general format of an array is something like:

    TYPE NAME[] = { first_entry, second_entry, third_entry };

The TYPE specifies what kind of data goes in each entry. For the blades[] array, the type is BladeConfig, and for the presets[] array, the type is Preset.

A BladeConfig looks something like this:

    {
      0,  // Blade ID resistance
      blade definitions,   // NUM_BLADES specifies how many blade definitions there are
      CONFIGARRAY(presets),
    }

If there are multiple BladeConfigs, ProffieOS will measure the resistance between the **blade data pin and GND** and use the BladeConfig that has the closest Blade ID. This decides what blade definitions and config arrays to use.

Each blade definition should use one of the following: (click for more info)

* [[WS281XBladePtr]] - new style pixel blade definition
* [[WS2811BladePtr]] - old style pixel blade definition
* [[SimpleBladePtr]] - blade for single LEDs and LED stars
* [[StringBladePtr]] - blade for old-fashioned 6-segment blades (or more with external FETs)
* [[SubBlade]] - A blade from a sub-section of a pixel string
* [[SubBladeReverse]] - Like SubBlade, but reverses indexing for zig-zag blades
* [[FASTLEDBladePtr]] - EXPERIMENTAL, used for dotstar blades
* [[DimBlade]] - Similar to SubBlade, but reduces the brightness of the blade.

The Preset array is made up of Presets, see [[Preset Configuration]] for details.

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

In this example, the Blade ID is used to select between the red and blue presets.  Also note that spaces and newlines are basically ignored, so we are free to write the configuration on one line or many lines as we please.


