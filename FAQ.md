## Troubleshooting

### The script doesn't allow me to change the color of tracks while they are highlighted!
**Solution:**

This is intentional. To change the color of one or more tracks that are currently highlighted you must first move the highlighteded area away from the track you want to color. Alternatively, you may switch away from the mixer-mode by pressing the cycle-button and then change the colors of any tracks you want.

Note: If you don't want the tracks in the controlled range to be highlighted at all, the highlight-feature can be disabled in the [config](/olyrhc/nanometer/wiki/Config).

##
### I don't like the color used for the highlighted tracks!
**Solution:**

You can set the color with the `HighlightColor` option in the config. Due to the way FL Studio works, the option only accepts negative float-values in RGBA-format. To get the correct value for a chosen color, you can do the following:

1) Right-click on an empty (not highlighted) track in the mixer. We'll use track 9 in this example.  
2) Select the "Rename / color..." option in the mixertrack menu.
3) Select the desired color. In this example, we'll pick Steel Blue. Click **Accept**.  
![](/images/trackcolor.png)
4) Enter the View-menu on the menu-bar and click on "Script Output".
5) Click in the box with the title "_Command to execute_" and type in: `getTrackColor(9)` and press enter.  
![](/images/script_output1.png)
6) Look for the negative number in the Output-window. Thus is the number you want!  
![](/images/script_output1.png)
7) Write this number in the config-file like this: `HighlightColor = -13279841`.
8) Save the config and click on the "Reload script" button in the Script Output window. The highlighted mixertracks are now blue!
