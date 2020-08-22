ProffieOS can load images and animations from the SD card.
Currently, this happens at boot, or when a new preset is selected. In the future, there will probably be more things that will trigger loading OLED images or animations from the SD card. Note that ProffieOS uses the same code to locate image files as it uses for sound files. This means that multiple numbered files can be used, and one of them will be selected randomly to show each time.

Currently, two images formats are supported: BMP and PBM  In each case, the pictures must be 128x32 or 32x128 and only use one bit per pixel. (two colors). In addition, PBMs must be saved in binary format, not ASCII.

During boot, ProffieOS will look in the first font directory for "boot.bmp", "bootNNN.bmp", "boot.pbm" or "bootNNN.pbm" (where NNN is a number).
During font changes, ProffieOS will look in the font directory for "font.bmp", "fontNNN.bmp" "font.pbm" or "fontNNN.pbm".

Images can also be animated, and there are two ways to animate an image for the OLED display. Looped, or non-looped. To make a looped animation, simply make the image taller. For instance, if you make your image 128x64, that will be a 2-frame looped animation. 128x96 is a 3-frame looped animation, etc.

To make non-looped animations, save each animation frame as it's own image, then simply concatenate the files together. On Linux or OSX, this can be done with the "cat" command, like so:

    cat font???.pbm >font.pbm

On windows, this can be done with the "copy" command, like so:

     copy /b ?.bmp font.pbm 

Note that the Imagemagik "convert" program can do this for you. You can directly convert an mp4 file into a pbm animation by using:

    convert file.mp4 font.pbm

To convert multiple .bmp files to one long animated vertical strip, use -append: (? is a wildcard, but is # of character specific)

    convert -append ????.bmp font.bmp
    
