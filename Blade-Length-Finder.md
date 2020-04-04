If you don't know how many LEDs are in your pixel strip blade, you can use the handy LengthFinder<> style to find out.<br/>
Set the blade length to 144 in your config's BladeConfig[] section.<br/>
Make a preset in your config something like this:

     { "fontname", "",
     StylePtr<LengthFinder<>>(),
     "Length\nFinder"},

Upload.<br/>
Turn saber on, goto that preset, enter Colorchange mode. This will light up exactly one led which moves as you rotate your hilt. It speaks the number of which led is lit up every 3 seconds or so. Rotate until the lit LED reaches the tip and then off the blade. <br/>
Go back one and that's your number. Edit the BladeConfig[] entry from 144 to your blade pixel number.<br/>

Enjoy!

