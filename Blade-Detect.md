Blade detection is activated by using the BLADE_DETECT_PIN define in the top section of the config file, like so:

    #define BLADE_DETECT_PIN 8

The pin number can either be just a number, or a symbolic name like "blade2Pin". With blade detection enabled, you can can have separate blade configurations for when there is no blade present, like this:

    BladesConfig blades[] = {
      { 5000,
        WS2811BladePtr<144, WS2811_ACTUALLY_800kHz | WS2811_GRB>(),
        CONFIGARRAY(p1)
      },
      { 10000,
        WS2811BladePtr<144, WS2811_ACTUALLY_800kHz | WS2811_GRB>(),
        CONFIGARRAY(p2)
      },
      { NO_BLADE,
        WS2811BladePtr<5. WS2811_ACTUALLY_800kHz | WS211_RGB>(),
        CONFIGARRAY(p3),
      }
    };

The blade detect pin will be monitored continuously, when it changes, the blade-id routines will be re-triggered. In addition, when not connected anything, blade id will will be offset by the value of NO_BLADE, which equals a billion.

The detection works by repeatedly switching between pull-up and pull-down mode and see if the input follows, or if it stays put at high or low. That means that it doesn't matter if the blade ID pin is connected to GND or BATT+, which is a good thing, because when connected to the '-' pad on a neopixel strip, that can flip between high and low when the FETs are turned on/off.

Please note that blade detect is separate from blade ID and cannot use the same pin.
