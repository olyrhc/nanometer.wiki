## Troubleshooting

#### The script doesn't allow me to change the color of tracks while they are highlighted!
### Solution:

This is intentional. To change the color of one or more tracks that are currently highlighted you must first move the highlighteded area away from the track you want to color. Alternatively, you may switch away from the mixer-mode by pressing the cycle-button and then change the colors of any tracks you want.

_**Note:** If you don't want the controlled mixertracks to be highlighted at all, the highlight-feature can be disabled with the `ColoredRange` option in the [config](/olyrhc/nanometer/wiki/Config)._

##
#### I don't like the color used for the highlighted tracks!
### Solution:

You can set it to your prefered color with the `HighlightColor` option in the [config](/olyrhc/nanometer/wiki/Config). Due to the way FL Studio works, the option only accepts negative float-values in RGBA-format. To get the correct value for a chosen color, you can do the following:

1) Right-click on an empty (not highlighted) track in the mixer. We'll use track 9 in this example. Select the "Rename / color..." option in the mixertrack menu.
2) Select the desired color. In this example, we'll pick Steel Blue. Click **Accept**.  
![](images/trackcolor.png)
3) Enter the View-menu on the menu-bar and click on "Script Output".
4) Click in the box with the title "_Command to execute_" and type in: `getTrackColor(9)` and press Enter.  
![](images/script_output1.png)
5) Look for the negative number in the Output-window. This is the number you want!  
![](images/script_output2.png)
6) Write this number in the config-file like this: `HighlightColor = -13279841`.
7) Save the config and click on the "Reload script" button in the Script Output window. The highlighted mixertracks are now blue!

##
#### The volume spikes/jumps when I move a slider or knob on the nanoKONTROL2
### Solution:

This happens when the position of the physical slider or knob is different than the position of the fader/pan-control in the mixer. The default setting of the nanometer script always updates the mixercontrols directly to the positions of the sliders/knobs on the nanoKONTROL2.

If you enable the `PickupValues` option in the config, the mixercontrols will instead wait for the position of the physical sliders/knobs to "catch up" before it starts to follow. This approach can feel a little clunky but can sometimes be preferable.

##
#### When I load my project, some of my mixer-track colors are missing!
### Solution:
