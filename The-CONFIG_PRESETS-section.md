The main purpose of the CONFIG_PRESETS section, is to define the blades[] array. However, the blades[] array contains pointers to the presets[] array(s), so we must also define those in this section. 

First, let's explain what an array is: It is a repeated list of data. The general format of an array is something like:

    TYPE NAME[] = { first_entry, second_entry, third_entry };

The TYPE specifies what kind of data goes in each entry. For the blades[] array, the type is BladeConfig, and for the presets[] array, the type is Preset.

A BladeConfig looks something like this:

    {
      0,  // blade id resistance
      blade definitions,   // there are as many blade definitions as specified by NUM_BLADES
      CONFIGARRAY(presets),
    }

If there are multiple BladeConfigs, ProffieOS will measure the resistance between the blade data pin and GND and . use the BladeConfig that has the closest blade ID. This decides what blade definitions and config arrays to use.
