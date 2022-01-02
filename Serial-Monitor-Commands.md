This is an incomplete list, but it contains some of the most useful commands you can use in the serial monitor.

Note, many of these will not work if you have #define DISABLE_DIAGNOSTIC_COMMANDS in your config file.

## sdtest

Tests the speed of the sd card. From ProffieOS 3.x and forward, this will read all the files in the current
font, then present an average speed and a histogram of how long it took to read each block and open each file.

## sdtest all

Like the "sdtest" command, but reads every file on the SD card, this can take a while.

## set_volume xxxx

Sets the current volume of the board. Overrides the value uploaded in your config.h file

## beep

Plays a few beeps, great for testing if your speaker is working.

## top

Prints statistics about how often things are running and how much cpu they are using. If something is slow, start by running this command a few times and see if something sticks out at you.

## pwd

Shows what font directory is currently active.

## cd <directory>

Use this font directory.

## play <file>

Plays a particular file.

## play_track <file>

Like "play", but uses the track player to play it, which means that you can stop the track with "stop_track".

## stop_track

Stops the currently playing track, if any.

## ccmode

Enter color change mode.

## clash

Trigger a clash

## force

Trigger a force push effect.

## blast

Trigger a blast effect.

## stab

Trigger a stab effect.

## lock

Toggle lockup mode.

## n

Go to next preset.

## p

Go to the previous preset.

## on

Turn the saber on.

## off

Turn the saber off.

## dir <directory>

Show the contents of a directory on the SD card.

## effects

Show how many effect files have been found in the current font directory.

## malloc

Show how much dynamic memory is allocated.

## version

Show the ProffieOS version.

## monitor <topic>

Toggle extra debug printouts. Topic is one of: swings, gyro, samples, touch, battery, pwm, clash, temp, strokes, serial, fusion, var

##  RebootDFU 

Reboot the board into bootloader mode.

##  scanid

Have the board deactivate all current blades, check the BladeID and pick a BladeConfig [] array based on the new detected BladeID.

##  whatison

Shows all the wav players, whether they are currently on or off, and what is loaded into each of them.

## pow / aux / aux2

These commands, (or any button name) can be used to send button events from the serial monitor.
See [[Button Commands]] for more information.
