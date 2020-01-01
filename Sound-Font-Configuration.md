A sound font is mostly made up of many sound files in a single directory. Let's take a look at the following example and break down the important aspects.

![font1/clash/001.wav](https://pub.rachni.com/img/2019-12-31_18-55-12.png "font1/clash/001.wav")

This file name is made up of four main parts:

* The directory (Yellow) - This can be anything you want, and is typically the name of the font. All sound and config files must be in the same final directory, but fonts can be organized in to as many sub-directories as you want. The first entry in the [presets\[\] array](The-CONFIG_PRESETS-section) specifies the full path to the font directory. For example, you can have your fonts sorted as `sith\1\sith1`, or `fonts\jedi\named\obiwan`, etc.
  * Note: While Proffie-based boards support long filenames, Teensy-based boards support a maximum of 8 characters for folder names. It is recommended to stick to this maximum to ensure full compatibility with any sound board. 

* The name (Magenta) - This is the name of the sound type, using the names specified below in the [Sound Effect Names](#Sound-Effect-Names) section. In this example, it's a clash sound.

* The number (Cyan) - If you want to have multiple sound effects of the same type, add a number to the end of the filename before the extension. The numbers can be in the following format:
  * 1,2,3, etc.
  * 01, 02, 03, etc.
  * 001, 002, 003, etc.

  The number sequence must be consistent and without any gaps. It's also possible to omit the number completely if there is only a single sound. When playing a sound, ProffieOS will generally pick one of them randomly. For looping sounds, ProffieOS will randomly pick one of the numbered files each time it starts over. This means it's possible to create a more interesting hum by having `hum.wav`, `hum1.wav`, `hum2.wav`, etc.
  * Note: While Proffie-based boards support long filenames, Teensy-based boards support a maximum of 8 characters for file names. It is recommended to stick to this maximum to ensure full compatibility with any sound board.

* The extension (Pink) - This specifies the type of file it is. It is recommended to use .wav files. 11khz, 22khz, and 44khz .wav files are supported, both mono and stereo. You may also use .raw and .usl, but they must be 44khz mono.

## Sound Effect Names
The name part of the filename needs to be one that ProffieOS can recognize. Sound fonts can either be monophonic (Plecter) or polyphonic (Naigon Electronics) style. ProffieOS will automatically decide if a directory contains a monophonic or polyphonic font based on the filenames. The following assumes you have a two button saber (PWR and AUX). If you do not, see the main [how to use ProffieOS](How-to-use-it) page for a summary of actions that are available to you and how to trigger them.

#### Monophonic (Plecter) Style
| Sound Name            | Effect |
|-----------------------|---|
| `boot`                | Played when ProffieOS boots up |
| `swing`               | Played when you move the saber around |
| `swingl` and `swingh` | If present, the [SmoothSwing algorithm](#SmoothSwing-Configuration) will be used to generate swing sounds from these files instead |
| `hum`                 | Played when the saber is on and stationary (looped) |
| `poweron`             | Played when you turn the saber on (Short press PWR button when off) |
| `poweroff` *1         | Played when you turn the saber off (Short press PWR button when on) |
| `clash`               | Played when you hit something with the saber |
| `force`               | Force use sound (Long press PWR and release) |
| `stab`                | Played when you make a stabbing motion (3.6 beta only) |
| `blaster`             | Played when you short press the AUX button |
| `lockup`              | Activated by holding PWR, then triggering a clash (looped until PWR is released) |
| `bgnlock`             | Played when lockup starts |
| `endlock`             | Played when lockup ends (if not present, clash is used) |
| `drag`                | Activated by pointing the saber down, holding PWR, and triggering a clash (looped until PWR is released) |
| `poweronf`            | Force power on (not yet implemented) |
| `font`                | Played when you switch to this font/preset. |

*1: You can also use `pwroff` instead (Unsure if these can be mixed or not)

Note: In monophonic mode, the end of all sounds (except `poweroff`) will smoothly join up with the beginning of the "hum" sound(s).

#### Polyphonic (Naigon Electronics) Style
| Sound Name            | Effect |
|-----------------------|---|
| `boot`                | Played when ProffieOS boots up |
| `swng`                | Played when you move the saber around |
| `swingl` and `swingh` | If present, the [SmoothSwing algorithm](#SmoothSwing-Configuration) will be used to generate swing sounds from these files instead |
| `hum`                 | Played when the saber is on and stationary (looped) |
| `out`                 | Played when you turn the saber on (Short press PWR button when off) |
| `in`                  | Played when you turn the saber off (Short press PWR button when on) |
| `clsh`                | Played when you hit something with the saber |
| `force`               | Force use sound (Long press PWR and release) |
| `stab`                | Played when you make a stabbing motion (3.6 beta only) |
| `blst`                | Played when you short press the AUX button |
| `lock`                | Activated by holding PWR, then triggering a clash (looped until PWR is released) |
| `bgnlock`             | Played when lockup starts |
| `endlock`             | Played when lockup ends (if not present, clash is used) |
| `drag`                | Activated by pointing the saber down, holding PWR, and triggering a clash (looped until PWR is released) |
| `font`                | Played when you switch to this font/preset. |

#### Thermal Detonator Props
* `bgnarm` - when the td is arming
* `armhum` - when the td is armed (looped)
* `endarm` - when the td is disarmed
* `boom` - when the td blows up

## SmoothSwing Configuration
When one or more set of `swingl`/`swingh` files are present, ProffieOS will activate the SmoothSwing algorithms. To decide if it should use V1 or V2, it will read a file called "smoothsw.ini". More information on how to configure this file can be found on its [wiki page](smoothsw.ini)

#### SmoothSwing V1
[Demo Video](https://www.youtube.com/watch?v=4AAYGw09bu0) ([Thexter's description](https://www.fx-sabers.com/forum/index.php?topic=51430))
Many thanks to Thexter for his excellent work on this algorithm. Smoothswing V1 doesn't actually use any of the variables from the configuration file. The swingl and swingh files are played in a loop. The software will then place a rotating plane through the blade of your saber, and if the saber swings in one direction across the plane, we'll play more of swingl and less of the background hum. If we swing in the other direction, we'll play more of swingh and less of the hum. The fade will never blend swingl and swingh directly, it will essentially cross-fade between the regular hum and one of swingl/swingh based on direction and strength of the swing.

#### SmoothSwing V2
[Demo Video](https://www.youtube.com/watch?v=LHpzbtBo-5w) ([Thexter's description](http://therebelarmory.com/thread/9138/smoothswing-v2-algorithm-description))
Smoothswing V2 has some similarties to V1, but is much better at producing natural swing- and spin-like sounds, and also produces more variety than the V1 algorithm. To do this, the swinglNN.wav and swinghNN.wav files are paired up. Whenever a swing is not going on (swing speed < SwingStrengthThreshold) a new pair if selected randomly. As we start swinging, we keep track of how many degrees the saber has swung so far, and at a randomly selected threshold, we start a cross-fade to go from swingl to swingh. The transition lasts for Transition1Degrees, and if the swing continues, we will eventually cross-fade back from swingh to swingl 180 degrees after the first threshold. The second transition is generally wider and is controlled by Transition2Degrees. The combined swing sound is then cross-faded with the regular hum based on the swing strength.