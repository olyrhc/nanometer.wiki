**Welcome to the nanometer wiki!**

## Introduction

nanometer is a script/program written in Python for FL Studio 20.7.3 and later. The main purpose of the script is to turn the Korg nanoKONTROL2 MIDI-device into a multi-functional control tool that not only controls the mixer but a number of other things as well.

The script also mirrors the peak meter in FL Studios mixer by rapid toggling of the light-buttons on the nanoKONTROL2 which together creates a cohesive peak meter made of lights. It works quite well and is made to be as accurate as possible, but is mainly intended as eye-candy.

## Prerequisites and installation

The nanometer-script consists of three files:

 * **`device_nanoKONTROL2.py`**  
_The main script_
 * **`config.py`**  
_Configuration script_
 * **`nanometer.nktrl2_data`**  
_Scene-data file for the KORG Kontrol Editor_

Before installing the script, your Korg nanoKONTROL2 must be setup to handle the MIDI CC-codes that the script uses to communicate with the device. To do this, you need to download and install the Korg Kontrol Editor first.

Open the included scene-data file `nanometer.nktrl2_data` in the Korg Kontrol Editor and write the scene-data to your unit. This will erase any previous scene-data you had before, so make sure you have a backup of it if you for some reason need to restore it later.

Once the scene-data file has been setup, it's time to install the script itself. 
Copy the entire folder named `KORG nanoKONTROL2` (containing the two .py files) into FL Studios user-data folder at the location where the MIDI-scripts are located.

In Windows, this usually means:
	**`%username%\Documents\Image-Line\FL Studio\Settings\Hardware\`**

When the files are in place, the script needs to be assigned to the KORG nanoKONTROL2 device in FL Studio.
Launch FL Studio and go to Options -> MIDI settings (in the menu).

Click on nanoKONTROL2 in the **Output** field and set **Port** to a unique number (not in use by any other device).  
<img src="images/settings_output.png">
  
Do the same in the **Input** field. Make sure the **Port** number matches the number you chose in the **Output** field above.  
<img src="images/settings_input.png">

Click on **Controller type** under the **Input** field.  
<img src="images/settings_controltype.png">  
It will bring up a huge list of devices to choose from. Click on the nanometer script in the list. If the script was installed correctly, it should show up as: `nanometer (KORG nanoKONTROL2)(user)`

Lastly, make sure the device is enabled. There should be a green light to the left of **Controller type**. (If it's not green, click on it).  
<img src="images/settings_enable.png">

If everything was done correctly, it should look something like this:  
<img src="images/settings_finished.png">

Before you close the MIDI settings window, press **Refresh device list** so the new changes takes hold.

The installation is now complete and the script should be active. Try it out by playing a sound in FL Studio and see if the buttons on your KORG nanoKONTROL2 lights up.

_**Notes:**_
1) _For more detailed instructions on how to install the Korg Kontrol Editor and write the scene-data file, please refer to [this page](/olyrhc/nanometer/wiki/Scene-data-setup)._
2) _The location of the user-data folder depends on your OS and how it's been set up in FL Studio. You can learn more about how to locate your user-data folder in [FL Studios manual](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/envsettings_files.htm)._
3) _The script will not work if you set its **Port** number to a number that's already used by another device!_


## Peak meter lights
The KORG nanoKONTROL2 has 3 horizontal rows of <img src="images/solo_button.png" alt="SOLO" width="25">, <img src="images/mute_button.png" alt="MUTE" width="25"> and <img src="images/rec_button.png" alt="REC" width="25"> buttons with lights. The nanometer-script triggers these lights on and off which gives the effect of lightbars, or "peak meters" that react to the sound output from FL Studio.

Stereo sounds will be indicated by two lightbars, one each on the <img src="images/solo_button.png" alt="SOLO" width="25"> and <img src="images/rec_button.png" alt="REC" width="25"> rows, the former for the left channel and the latter for the right channel. Mono sounds will instead be indicated by a single lightbar on the <img src="images/mute_button.png" alt="MUTE" width="25"> row. The nanometer script automatically distinguishes between stereo/mono and will switch between the lightbars immediately when the signal changes.

The lights react to sound starting at -48dB and above. If the signal goes above 0dB (i.e. is "clipping"), the nanometer-script will indicate this by keeping the last button in that respective row lit for approximately 2-3 seconds.

_**Notes:**_
1) _The_ `BigMeter` _option can be used to replace the stereo/mono lightbars with a single lightbar that engages all three rows simultaneously._
2) _The clipping-feature can be disabled with the_ `Clipping` _option._
3) _The peak meter function is always enabled by default and will react to any sound coming out of the Master-track. This can be changed with the_ `SelectedPeak` _option. Please refer to the [config](/olyrhc/nanometer/wiki/Config) for more peak meter options._

## Transport-buttons

The transport-buttons consists of REWIND: <img src="images/rewind_button.png" width="27">, FORWARD: <img src="images/forward_button.png" width="27">, STOP: <img src="images/stop_button.png" width="27">, PLAY: <img src="images/play_button.png" width="27"> and RECORD: <img src="images/record_button.png" width="27">. They will trigger the corresponding functions in FL Studio.  

_**Note:** The <img src="images/record_button.png" alt="RECORD" width="27"> button will flash in sync to the tempo while recording._

### Pattern or Song mode

The <img src="images/stop_button.png" alt="STOP" width="27"> button doubles as the pattern/song mode toggle switch. To change between pattern/song mode; press the button and hold it down for 1 second.

### Quick save

Hold down <img src="images/cycle_button.png" alt="CYCLE" width="35"> and press the <img src="images/record_button.png" alt="RECORD" width="27"> button to save the current project in FL Studio. The button will flash 3 times to indicate that the save was triggered.

## Pause mode
Pause mode automatically becomes active when FL Studio and the nanoKONTROL2 has been inactive for a period of at least 5 minutes. In this mode, the <img src="images/solo_button.png" alt="SOLO" width="25">, <img src="images/mute_button.png" alt="MUTE" width="25"> and <img src="images/rec_button.png" alt="REC" width="25"> buttons will light up randomly in intervals until either a button is pressed or the script detects some activity in FL Studio.

_**Note:** The inactivity time can be changed with the_ `SleepTimer` _option. Please refer to the [config](/olyrhc/nanometer/wiki/Config)._

## Control modes

The nanometer script currently has three individual control-modes: The mixer, the channelrack and the Playlist. At startup, the mixer mode is active. To switch mode, press the <img src="images/cycle_button.png" alt="CYCLE" width="35"> button.

_**Note:** Each individual control mode can be disabled permanently. Please refer to the [config](/olyrhc/nanometer/wiki/Config)._

## Mixer controls

The nanometer script gives you full control of all the insert tracks in the mixer including the master
track. The nanoKONTROL2 has 8 control groups, each with it's own slider, knob and buttons for SOLO: <img src="images/solo_button.png" width="25">, MUTE: <img src="images/mute_button.png" width="25"> and REC: <img src="images/rec_button.png" width="25">. At startup, the control groups will control insert tracks 1 to 8.

### Moving controlled tracks

The 8 insert tracks that are currently controlled by the nanoKONTROL2 are marked in green by default and has brackets around their names. Press the <img src="images/marker_buttons.png" alt="PREV/NEXT MARKER" width="80"> buttons to move the marked tracks left or right of their current position by 1 track for each press.

You can also relocate all the controlled tracks anywhere in the mixer by clicking on the track you want to control and pressing the <img src="images/set_button.png" alt="SET MARKER" width="35"> button. The marked/controlled tracks will then be moved to the track you selected.

_**Notes:**_
1) The color marking and name bracketing can be disabled.
2) _The master track can be locked to the first control group with the_ `StickyMaster` _option. Please refer to the [config](/olyrhc/nanometer/wiki/Config) for more mixer options._

### Selecting tracks

Press the <img src="images/track_buttons.png" alt="PREV/NEXT TRACK" width="80"> buttons to select the previous or next track in the mixer. By default, it steps through all the tracks in the mixer.  

_**Note:** This can be changed with the_ `TrackRangeOnly` _option to only step through the tracks within the current controlled group instead. Please refer to the [config](/olyrhc/nanometer/wiki/Config)._

### Sliders and Knobs

The sliders and knobs on the nanoKONTROL2 controls the faders and the panning in the mixer. The default behaviour will instantly move the faders and panning in the mixer to the corresponding position of the physical slider/knob.

_**Notes:**_
1) _The_ `PickupValues` _option affects how the faders/knobs in FL Studio react to the physical sliders/knobs. Please refer to the [config](/olyrhc/nanometer/wiki/Config)._
2) _Be aware that the colors of the controlled tracks in the mixer can interfere with your own color-scheme, particularly when saving a project while the mixer-mode is active. Please refer to the FAQ for more info on how to mitigate this problem._

### SOLO and MUTE buttons

The <img src="images/solo_button.png" alt="SOLO" width="25"> and <img src="images/mute_button.png" alt="MUTE" width="25"> buttons are used to toggle Solo/Mute for each of the 8 insert tracks marked in the mixer. The buttons will be lit while the tracks are in their respective soloed/muted state. This only works while the peak meter lightbars are inactive.

_**Note:** The peak meter lightbars can be disabled permanently with the_ `PeakMeter` _option. Please refer to the [config](/olyrhc/nanometer/wiki/Config)._

### REC button

Press the <img src="images/rec_button.png" alt="REC" width="25"> button in each of the control groups to select the mixer track of that particular group.  

_**Note:** This behaviour can be changed with the_ `ArmedTracks` _option to control the arm switch of each track instead. Please refer to the [config](/olyrhc/nanometer/wiki/Config)._


## Channelrack controls

_**Note:** The nanometer script treats the channelrack controls as an individual mode. While the channelrack control mode is active, the mixer and playlist controls will be disabled. You can easily switch between the modes by pressing the <img src="images/cycle_button.png" alt="CYCLE" width="35"> button._

### Selecting channels

Pressing the <img src="images/marker_buttons.png" alt="PREV/NEXT MARKER" width="80"> buttons will step between the channels in the channelrack.

### Soloing and muting channels

The <img src="images/solo_button.png" alt="SOLO" width="25"> and <img src="images/mute_button.png" alt="MUTE" width="25"> buttons in the first control group will Solo/Mute the currently selected channel. When soloed/muted, the buttons will be lit to indicate the current state.

### Displaying a plugin window

Press <img src="images/set_button.png" alt="SET MARKER" width="35"> to display the plugin window of the selected channel. Pressing it a second time will close the window.

### Mixer Track Routing

The knob in the first control group can be used change the mixer track routing of the currently selected channel. Turning the knob will scroll through the targeted tracks in the mixer.

_**Note:** The default setting may cause the targeted tracks to "jump" when the physical knob is not aligned with the targeted track. This can be prevented by enabling the_ `PickupValues` _option. Please refer to the [config](/olyrhc/nanometer/wiki/Config)._


## Playlist controls

_**Note:** The nanometer script treats the playlist controls as an individual mode. While the playlist control mode is active, the mixer and channelrack controls will be disabled. You can easily switch between the modes by pressing the <img src="images/cycle_button.png" alt="CYCLE" width="35"> button._

### Selecting patterns

Press the <img src="images/track_buttons.png" alt="PREV/NEXT TRACK" width="80"> buttons to step between patterns in the pattern panel / picker panel.

### Opening the Pianoroll

Press <img src="images/set_button.png" alt="SET MARKER" width="35"> to toggle the pianoroll window on or off.

### Adding and deleting markers

Hold down <img src="images/cycle_button.png" alt="CYCLE" width="35"> and press <img src="images/set_button.png" alt="SET MARKER" width="35"> to add a new marker at the current position in the playlist. If the current position already has a marker, it will be deleted instead.

### Scrolling between markers

Press the <img src="images/marker_buttons.png" alt="PREV/NEXT MARKER" width="80"> buttons to move the playhead between any markers present in the playlist. If there are no markers, the playhead will move to the previous or next bar instead.

### Zooming horizontally and vertically

Move the slider in the first control group to zoom horizontally in/out of the playlist view. The slider in the second control group will zoom vertically.

_**Hint:** Both sliders can be moved simultaneously to zoom horizontally and vertically at the same time!_

### Adjusting the tempo

The knob in the first control group can be used to adjust the tempo from 80 to 205 BPM in 1 BPM increments. The range can be changed in the [config](/olyrhc/nanometer/wiki/Config).  

_**Note:** This function is also affected by the_ `PickupValues` _option._
