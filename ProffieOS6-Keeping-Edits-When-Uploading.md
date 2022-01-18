In ProffieOS6, all edits made to your presets or settings in either [Edit Mode](https://fett263.s3.us-east-2.amazonaws.com/proffieOS6-edit-mode.html) or using [ProffieOS Workbench (WebUSB)](https://github.com/profezzorn/ProffieOS/wiki/WebUSB) are saved to your SD card in various *.ini files.  
NOTE: It is strongly recommended you save a backup of all SD card contents (fonts and *.ini files) after making edits in case your SD card is erased or corrupted.

Typically, whenever you reupload through Arduino the existing .ini files are ignored.  In order to prevent this you will want to include this define in your config BEFORE you make your edits.

`#define KEEP_SAVEFILES_WHEN_PROGRAMMING`

This define will allow you to keep all previous Edits (so long as the .ini files were not erased or overwritten).

### However, it's important to note the following.  

#1 With #define KEEP_SAVEFILES_WHEN_PROGRAMMING changes to fonts or tracks in the config you upload will not be seen so if you change the font or track on a preset the OS will continue to use the font and track that were set in the presets.ini for that preset.  You would have to use Edit Mode, ProffieOS Workbench or manually change the font or track in the .ini file after the upload to reflect the change.

#2a The style number in presets.ini is based on the order of the styles in the recently uploaded config beginning with 0.  So all styles in the first preset of your config are equal to "style number 0".  So if you change style code in a preset all presets that were edited to use "style number 0" will reflect the new style from the most recently uploaded config.  
If this is not desired it is recommended you add new style code to a new preset at the end of the config and use an editing method to change on the desired presets.

#2b Related to above if you add a new preset to your config and upload it will not be visible on the saber until you use Edit Mode or ProffieOS Workbench to Copy Preset (add a preset) and then select the new style number and set up the font and track.  This is because presets.ini will not have a reference to new presets uploaded.  The style code from your new presets is stored on the board (if upload is successful) but there won't be any presets in the .ini that utilize. 
The easiest way to get the new style into a preset is to use Copy Preset for an existing preset, then Edit the style number to use the new style code and change Font and Track as desired.

#3 **You should not remove presets from your config**.  
Because presets.ini is not updated on upload with this define if you upload a config missing a style number that is referenced it will cause the board to lock up.  So if your original config had 15 presets and you upload a config that removes a preset presets.ini will reference style number 14 but it will not exist on the board.  
The simplest approach would be to replace the style for that preset in your config if you no longer wish to use that specific style code (see #2a above).
If you only wish to not have the preset on your saber but don't need to remove the style code, just select the preset and use the Delete Preset functionality in Edit Mode or ProffieOS Workbench.
If it's absolutely necessary to remove the style entirely then you will need to manually update your presets.ini file to change all instances of the style number(s) removed keeping in mind they are always sequential from the first preset starting at 0 to the final preset (being equal to preset # - 1).  So if you have 15 presets the final style number is "14".  If you delete the last preset in your config and upload (without replacing) you would need to manually change any preset the uses:

`style=builtin 14 1`

and change the "14" to any number between 0 and 13 corresponding to the style you want.  See [Edit presets.ini by Hand](https://github.com/profezzorn/ProffieOS/wiki/Editing-presets.ini-by-hand) for more information.