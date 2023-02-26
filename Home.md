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

Before installing the script, your Korg nanoKONTROL2 must be setup to handle the MIDI CC-codes that the script uses to communicate with the device. To do this, you need to [download](https://www.korg.com/us/support/download/product/1/133/) and install the Korg Kontrol Editor first.

Open the included scene-data file `nanometer.nktrl2_data` in the Korg Kontrol Editor and [write the scene-data to your unit](/olyrhc/nanometer/wiki/Scene-data-setup). This will erase any previous scene-data you had before, so make sure you have a backup of it if you for some reason need to restore it later.

Once the scene-data file has been setup, it's time to install the script itself. 
Copy the entire folder named `KORG nanoKONTROL2` (containing the two .py files) into FL Studios user-data folder at the location where the MIDI-scripts are located.

In Windows, this usually means:
	**`%username%\Documents\Image-Line\FL Studio\Settings\Hardware\`**

When the files are in place, the script needs to be assigned to the KORG nanoKONTROL2 device in FL Studio.
Launch FL Studio and go to Options -> MIDI settings (in the menu).

Click on nanoKONTROL2 in the **Output** field and set **Port** to a unique number (not in use by any other device).  
![](images/settings_output.png)
  
Do the same in the **Input** field. Make sure the **Port** number matches the number you chose in the **Output** field above.  
![](images/settings_input.png)

Click on **Controller type** under the **Input** field.  
![](images/settings_controltype.png)  
It will bring up a huge list of devices to choose from. Click on the nanometer script in the list. If the script was installed correctly, it should show up as: `nanometer (KORG nanoKONTROL2)(user)`

Lastly, make sure the device is enabled. There should be a green light to the left of **Controller type**. (If it's not green, click on it).  
![](images/settings_enable.png)

If everything was done correctly, it should look something like this:  
![](images/settings_finished.png)

Before you close the MIDI settings window, press **Refresh device list** so the new changes takes hold.

The installation is now complete and the script should be active. Try it out by playing a sound in FL Studio and see if the buttons on your KORG nanoKONTROL2 lights up.

_**Notes:**_
1) _For more detailed instructions on how to install the Korg Kontrol Editor and write the scene-data file, please see [this page](/olyrhc/nanometer/wiki/Scene-data-setup)._
2) _The location of the user-data folder depends on your OS and how it's been set up in FL Studio. You can learn more about how to locate your user-data folder in [FL Studios manual](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/envsettings_files.htm)._
3) _The script will not work if you set its **Port** number to a number that's already used by another device!_


## Peak meter lights
The KORG nanoKONTROL2 has 3 horizontal rows of ![SOLO](images/solo_button.png), ![MUTE](images/mute_button.png) and ![REC](images/rec_button.png) buttons with lights. The nanometer-script triggers these lights on and off which gives the effect of lightbars, or "peak meters" that react to the sound output from FL Studio.

Stereo sounds will be indicated by two lightbars, one each on the ![SOLO](images/solo_button.png) and ![REC](images/rec_button.png) rows, the former for the left channel and the latter for the right channel. Mono sounds will instead be indicated by a single lightbar on the ![MUTE](images/mute_button.png) row. The nanometer script automatically distinguishes between stereo/mono and will switch between the lightbars immediately when the signal changes.

The lights react to sound starting at -48dB and above. If the signal goes above 0dB (i.e. is "clipping"), the nanometer-script will indicate this by keeping the last button in that respective row lit for approximately 2-3 seconds.

_**Notes:**_
1) _The [BigMeter](/olyrhc/nanometer/wiki/Config#BigMeter) option can be used to replace the stereo/mono lightbars with a single lightbar that engages all three rows simultaneously._
2) _The clipping-feature can be disabled with the [Clipping](/olyrhc/nanometer/wiki/Config#Clipping) option._
3) _The peak meter function is always enabled by default and will react to any sound coming out of the Master-track. This can be changed with the [SelectedPeak](/olyrhc/nanometer/wiki/Config#SelectedPeak) option. Please see the [config](/olyrhc/nanometer/wiki/Config) for more peak meter options._

## Transport-buttons

The transport-buttons consists of:
* ![](images/rewind_button.png) (REWIND)
* ![](images/forward_button.png) (FORWARD)
* ![](images/stop_button.png) (STOP)
* ![](images/play_button.png) (PLAY)
* ![](images/record_button.png) (RECORD)  

They will trigger the corresponding functions in FL Studio.  

_**Note:** From v1.2 the ![PLAY](images/play_button.png) button will now flash in sync with the tempo during playback. This can be changed via the [PlayBlinkTempo](/olyrhc/nanometer/wiki/Config#PlayBlinkTempo) option to get the old behaviour where the Play button stays lit during playback and the ![RECORD](images/record_button.png) button flashes in sync to the tempo while recording._

### Pattern or Song mode

The ![STOP](images/stop_button.png) button doubles as the pattern/song mode toggle switch. To change between pattern/song mode; press the button and hold it down for 1 second.

### Metronome

Press & hold the ![PLAY](images/play_button.png) button for approximately 1 second to toggle the metronome on or off.

### Quick save

Hold down ![CYCLE](images/cycle_button.png) and press the ![RECORD](images/record_button.png) button to save the current project in FL Studio. The button will flash 3 times to indicate that the save was triggered.

## Pause mode
Pause mode automatically becomes active when FL Studio and the nanoKONTROL2 has been inactive for a period of at least 5 minutes. In this mode, the ![SOLO](images/solo_button.png), ![MUTE](images/mute_button.png) and ![REC](images/rec_button.png) buttons will light up randomly in intervals until either a button is pressed or the script detects some activity in FL Studio.

_**Note:** The inactivity time can be changed with the [SleepTimer](/olyrhc/nanometer/wiki/Config#SleepTimer) option._

## Control modes

By default, the nanometer script uses three individual control-modes: The mixer, the channelrack and the playlist. At startup, the mixer mode is active. To switch mode, press the ![CYCLE](images/cycle_button.png) button.

When switching modes, the transport buttons will flash rapidly to indicate the active mode:
* One flashing button means that the first mode (default: the mixer) is active.
* Two flashing buttons means the second mode
* ...and so on.

Apart from the three default modes, there's an optional fourth control mode: the controller link mode (disabled by default) that can be activated in the [config](/olyrhc/nanometer/wiki/Config#ControllerLinkMode).


_**Notes:**_
1) _Each individual control mode can be disabled permanently (i.e. you can remove one or several control modes you're not interested in). Please see the [config](/olyrhc/nanometer/wiki/Config)._
2) _The flashing effect of the transport buttons can be disabled with the [ModeBlink](/olyrhc/nanometer/wiki/Config#ModeBlink) option._

## Mixer controls

The nanometer script gives you full control of all the insert tracks in the mixer including the master
track. The nanoKONTROL2 has 8 control groups, each with it's own slider, knob and buttons for SOLO: ![](images/solo_button.png), MUTE: ![](images/mute_button.png) and REC: ![](images/rec_button.png). At startup, the control groups will control insert tracks 1 to 8.

### Moving controlled tracks

The 8 insert tracks that are currently controlled by the nanoKONTROL2 are marked in either red or green by default (see the notes below). Press the ![PREV/NEXT MARKER](images/marker_buttons.png) buttons to move the marked tracks left or right of their current position by 1 track for each press.

You can also relocate all the controlled tracks anywhere in the mixer by clicking on the track you want to control and pressing the ![SET MARKER](images/set_button.png) button. The marked/controlled tracks will then be moved to the track you selected.

_**Notes:**_
1) _Since v1.2 of the script, the control tracks are marked by a red rectangle. This requires at least v20.9+ of FL Studio to work. In earlier versions, the script will mark the tracks by setting their color to green._
2) _Be aware that the green coloring of the controlled tracks can interfere with your own color-scheme, particularly when saving a project while the mixer-mode is active. Please see the [FAQ & Troubleshooting](/olyrhc/nanometer/wiki/FAQ) page for more details._

### Locking the master track

Hold ![CYCLE](images/cycle_button.png) and press ![SET MARKER](images/set_button.png) to lock the master track to the first control group. Any subsequent moving of the controlled tracks will only move the tracks assigned to control groups 2 to 8. To remove the lock, hold ![CYCLE](images/cycle_button.png) and press ![SET MARKER](images/set_button.png) again.

### Selecting tracks

There are two ways you can select tracks:

* Pressing the ![PREV/NEXT TRACK](images/track_buttons.png) buttons will select the previous or next track. The default setting will step through all the tracks in the mixer. 

* By default, pressing one of the ![REC](images/rec_button.png) buttons will select the track in each particular control group from the tracks in the currently controlled track-range.

_**Notes:**_

1) _The [TrackRangeOnly](/olyrhc/nanometer/wiki/Config#TrackRangeOnly) config option can be set to limit the Track-buttons to only step through the tracks that are currently controlled._	
2) _If the [ArmedTracks](/olyrhc/nanometer/wiki/Config#ArmedTracks) config option is enabled, the ![REC](images/rec_button.png) buttons can no longer be used to select tracks._
3) _If the [MultiSelect](/olyrhc/nanometer/wiki/Config#MultiSelect) config option is enabled, the script will let you select multiple tracks. This can be used in conjunction with the Multi volume control function._
4) _The [HighlightTimer](/olyrhc/nanometer/wiki/Config#HighlightTimer) config option can be set to automatically disable the highlighting of the mixer tracks if no controls have been touched within a specified time._
 
### Volume and pan controls

The sliders and knobs on the nanoKONTROL2 controls the volume and the panning in the mixer. From v1.2 of the script, you may also control the stereo separation by holding down ![CYCLE](images/cycle_button.png) and turning the knobs.

_**Notes:**_
1) _Pickup mode is supported in FL Studio 20.9+ only._
2) _Stereo separation only works when the knobs are not [linked](/olyrhc/nanometer/wiki#controller-linking) to something in FL Studio._

### Multi volume control

From v1.3 of the script, multiple tracks can be controlled simultaneously. To do this, you must first select more than one track (from anywhere in the mixer) by either Control+Shift clicking on the tracks or by selecting them with the ![REC](images/rec_button.png) buttons (only works when the [MultiSelect](/olyrhc/nanometer/wiki/Config#MultiSelect) config option is enabled). After the selection is complete, all the selected tracks will respond in unison when one (any) of the sliders on the nanoKontrol2 is moved.

When raising the volume of multiple tracks, the volume of all the faders will max out at +5.6dB. To prevent the volume difference between the tracks to "collapse", you can hold down the ![SET MARKER](images/set_button.png) button to make the faders stop as soon as the loudest of the selected tracks has reached its maximum point at 5.6dB. This can be set as the default behaviour in the config with the [PreserveMixDiff](/olyrhc/nanometer/wiki/Config#PreserveMixDiff) option.

### Volume fine tuning

From v1.3 of the script, the volume of the currently selected track/tracks can be fine-tuned by holding down the ![SET MARKER](images/set_button.png) button and pressing one of the ![PREV/NEXT TRACK](images/track_buttons.png) buttons.

_**Note:** The volume will be increased/decreased in steps of 0.1dB. If you keep holding the buttons pressed, the fine-tuning will repeat infinitely until the buttons are released._


### SOLO and MUTE buttons

The ![SOLO](images/solo_button.png) and ![MUTE](images/mute_button.png) buttons are used to toggle Solo/Mute for each of the 8 insert tracks marked in the mixer. The buttons will be lit while the tracks are in their respective soloed/muted state. This only works while the peak meter lightbars are inactive.

_**Note:** The peak meter lightbars can be disabled permanently with the [PeakMeter](/olyrhc/nanometer/wiki/Config#PeakMeter) option._

### REC button (selecting or arming tracks)

By default, the ![REC](images/rec_button.png) buttons are used to select tracks within the currently controlled track-range.

Alternatively, the ![REC](images/rec_button.png) buttons can be used to control the arm switch of each track by setting the [ArmedTracks](/olyrhc/nanometer/wiki/Config#ArmedTracks) option in the config. This will disable the track-selection though.


## Channelrack controls

_**Note:** The nanometer script treats the channelrack controls as an individual mode. While the channelrack control mode is active, the mixer and playlist controls will be disabled. You can easily switch between the modes by pressing the ![CYCLE](images/cycle_button.png) button._

### Selecting channels

Pressing the ![PREV/NEXT MARKER](images/marker_buttons.png) buttons will step between the channels in the channelrack.

### Soloing and muting channels

The ![SOLO](images/solo_button.png) and ![MUTE](images/mute_button.png) buttons in the first control group will Solo/Mute the currently selected channel. When soloed/muted, the buttons will be lit to indicate the current state.

### Displaying a plugin window

Press ![SET MARKER](images/set_button.png) to display the plugin window of the selected channel. Pressing it a second time will close the window.

### Mixer Track Routing

The knob in the first control group can be used change the mixer track routing of the currently selected channel. Turning the knob will scroll through the targeted tracks in the mixer (the knob first needs to be turned until it picks up the position of the targeted mixer track).

_**Note:** The Mixer Track Routing knob always uses pickup-mode regardless of what it's set to in FL Studios MIDI settings._


## Playlist controls

_**Note:** The nanometer script treats the playlist controls as an individual mode. While the playlist control mode is active, the mixer and channelrack controls will be disabled. You can easily switch between the modes by pressing the ![CYCLE](images/cycle_button.png) button._

### Selecting patterns

Press the ![PREV/NEXT TRACK](images/track_buttons.png) buttons to step between patterns in the pattern panel / picker panel.

### Opening the Pianoroll

Press ![SET MARKER](images/set_button.png) to toggle the pianoroll window on or off.

### Adding and deleting markers

Hold down ![CYCLE](images/cycle_button.png) and press ![SET MARKER](images/set_button.png) to add a new marker at the current position in the playlist. If the current position already has a marker, it will be deleted instead.

### Scrolling between markers

Press the ![PREV/NEXT MARKER](images/marker_buttons.png) buttons to move the playhead between any markers present in the playlist. If there are no markers, the playhead will move to the previous or next bar instead.

### Zooming horizontally and vertically

Move the slider in the first control group to zoom horizontally in/out of the playlist view. The slider in the second control group will zoom vertically.

_**Hint:** Both sliders can be moved simultaneously to zoom horizontally and vertically at the same time!_

### Adjusting the tempo

The knob in the first control group can be used to adjust the tempo from 80 to 205 BPM in 1 BPM increments. Turn the knob until you find the correct position where it affects the tempo.

_**Notes:**_
1) _The Tempo-knob always uses pickup-mode regardless of what it's set to in FL Studios MIDI settings._
2) _The [TempoBase](/olyrhc/nanometer/wiki/Config#TempoBase) option can be used to set the tempo range._


## Controller linking

The nanometer script supports [FL Studios controller link](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/automation_linking.htm) feature.
The ![SOLO](images/solo_button.png), ![MUTE](images/mute_button.png), ![REC](images/rec_button.png) buttons and the sliders + knobs can be linked and used in two ways:

1. From the mixer, channel rack or playlist mode.  
Hold down ![CYCLE](images/cycle_button.png) and press/move the desired button, slider or knob simultaneously. Its midi-CC will be picked up by FL Studio and can be linked.
2. From the optional controller link mode (_disabled by default, please see the [config](/olyrhc/nanometer/wiki/Config#ControllerLinkMode) option_).  
When enabled, the script inserts an extra control mode (placed after the playlist mode) that can be switched to by quick-pressing ![CYCLE](images/cycle_button.png). When this mode is active, midi-CC will be sent from the ![SOLO](images/solo_button.png), ![MUTE](images/mute_button.png) and ![REC](images/rec_button.png) buttons + the sliders and knobs _directly_ (i.e. without the need to simultaneously hold ![CYCLE](images/cycle_button.png)).

##
Problems? Please read the [FAQ & Troubleshooting](/olyrhc/nanometer/wiki/FAQ) page.