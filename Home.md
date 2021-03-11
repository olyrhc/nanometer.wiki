**Welcome to the nanometer wiki!**

Introduction
------------
nanometer is a script/program written in Python for FL Studio 20.7.3 and later. The main purpose of the script is to turn the Korg nanoKONTROL2 MIDI-device into a multi-functional control tool that not only controls the mixer but a number of other things as well.

The script also mirrors the peak meter in FL Studios mixer by rapid toggling of the light-buttons on the nanoKONTROL2 which together creates a cohesive peak meter made of lights. It's made to be as accurate as possible and works quite well, but is mainly intended as eye-candy.

Prerequisites and Installation
------------------------------
The nanometer-script consists of three files:

 *	**device_nanoKONTROL2.py**
	The main script
 *	**config.py**
	Configuration script
 *	**nanometer.nktrl2_data**
	Scene-data file for the KORG Kontrol Editor

Before installing the script, your Korg nanoKONTROL2 must be setup to handle the MIDI CC-codes that the script uses to communicate with the device. To do this, you need to download and install the Korg Kontrol Editor first.

Open the included scene-data file "nanometer.nktrl2_data" in the Korg Kontrol Editor and write the scene-data to your unit. This will erase any previous scene-data you had before, so make sure you have a backup of it if you for some reason need to restore it later.

**Note:** For more detailed instructions on how to install the Korg Kontrol Editor and write the scene-data file, please refer to [this page]().

Once the scene-data file has been setup, it's time to install the script itself. 
Copy the folder named "KORG nanoKONTROL 2" (containing the two script files) to FL Studios script-folder. In Windows, this is usually located in the following location:
	C:\Users\<Your Name>\Documents\Image-Line\FL Studio\Settings\Hardware\

The location depends on your OS and how it's been set up in FL Studio. You can learn more about how to locate your user-data folder in [FL Studios manual](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/envsettings_files.htm).

## The peak meter lights
The KORG nanoKONTROL2 has 8 rows of Solo, Mute and Record buttons with lights. The nanometer-script
triggers these lights on and off which gives the effect of two moving light-bars, or "peak meters" that
react to the sound produced by FL Studio.

The nanometer-script will automatically detect if the current audio-signal is Stereo or Mono.
A stereo-signal will produce two light rows, one each on the Solo and Record-buttons, the former for
the left channel and the latter for the right channel. A mono-signal will instead engage all three rows
(Solo, Mute and Record) at the same time.

The lights reacts to sound starting at -48dB and above. If the signal goes above 0dB (i.e. is "clipping"), the nanometer-script will indicate this by lighting up the last light in that row for approximately 3 seconds. This feature can be disabled with the "Clipping" option. Please refer to the config.

By default, the peak meter function is always enabled and will react to any sound coming out of the Master-track. This can be changed with the "SelectedPeak" option. Please refer to the config for more peak meter options.

## Pause mode
Pause mode automatically becomes active when FL Studio and the nanoKONTROL2 has been inactive for a period of at least 5 minutes. This can be changed with the "SleepTimer" option. Please refer to the config.

In this mode, the SOLO, MUTE and RECORD buttons will light up randomly in intervals until either a button is pressed or the script detects some activity in FL Studio.

## The transport-buttons

The transport-buttons consists of REWIND, FORWARD, STOP, PLAY and RECORD. They will trigger the corresponding functions in FL Studio.

### Pattern or Song-mode

The STOP button doubles as the loop-mode toggle switch. To change between Pattern/Song-mode; press and hold down the Stop-button for 1 second.

**Note:** The RECORD-button will flash in sync to the tempo while recording.

### Quick save

Hold down CYCLE and press the RECORD button to save the current project in FL Studio. The RECORD button will quickly flash 3 times to indicate that the save was triggered.


## Control modes

The nanometer script currently has three individual control-modes: The mixer, the channelrack and the Playlist. At startup, the mixer mode is active. To switch mode, press the CYCLE button.



## Mixer controls

The nanometer script gives you full control of all the insert tracks in the mixer including the master
track. The nanoKONTROL2 has 8 control groups, each with it's own slider, knob and buttons for SOLO, MUTE and REC. At startup, the 8 control groups will control insert tracks 1 to 8.

### Moving the controlled tracks

The 8 insert tracks that are currently controlled by the nanoKONTROL2 are marked in green by default and has brackets around their names (please refer to the config). Press the PREV/NEXT MARKER buttons to move the controlled tracks left or right of their current position by 1 track for each press.

You can also relocate all the controlled tracks anywhere in the mixer by clicking on the track you want to control and and then press the SET MARKER button. The whole group will then move to the track you selected.

**Note:** The master track can be locked to the first control group with the "StickyMaster" option. Please refer to the config.

### Selecting tracks

Press the <img src="images/track_buttons.png" alt="PREV/NEXT TRACK" width="80"> buttons to select the previous or next track in the mixer. By default, it steps through all the tracks in the mixer. You may change the "TrackRangeOnly" option to only step through the tracks within the current controlled group instead. Please refer to the config.

### Sliders / Knobs

The sliders and knobs on the nanoKONTROL2 controls the faders and the panning in the mixer. The default behaviour will instantly move the faders and panning in the mixer to the corresponding position of the physical slider/knob.

**Notes:**

1) The "PickupValues" option affects how the faders/knobs in FL Studio reacts to the physical sliders/knobs. Please refer to the config.

2) Be aware that the colors of the controlled tracks in the mixer can interfere with your own color-scheme, particularly when saving a project while the mixer-mode is active. Please refer to the FAQ for more info on how to mitigate this problem.

### SOLO and MUTE buttons

The SOLO and MUTE buttons are used to toggle Solo/Mute for each of the 8 insert tracks in the controlled group. The buttons will be lit while the tracks in the control groups are soloed/muted. This only works while
the peak meter is inactive.

**Note:** The peak meter can be disabled permanently with the "PeakMeter" option. Please refer to the config.

### REC button

Press the REC button in each of the control groups to select the mixer track of that particular group. This behaviour can be changed with the "ArmedTracks" option to control the arm switch of each track instead. Please refer to the config.



## Channelrack controls

**Note:** The nanometer script treats the channelrack functions as an individual mode. While the channelrack control mode is active, the mixer and playlist controls will be disabled. You can easily switch between the modes by pressing the CYCLE button.

### Select channel

Pressing the PREV/NEXT MARKER buttons will step between the channels in the channelrack.

### SOLO/MUTE channels

The SOLO and MUTE buttons in the first control group will Solo/Mute the selected channel. The buttons will also light up to indicate if the selected channel is currently soloed or muted.

### Show plugin window

Press SET MARKER to display the plugin window of the selected channel. Pressing it a second time will close the window.

### Mixer Track Routing

The knob in the first control group can be used change the mixer track routing of the currently selected channel. Turning the knob will scroll through the targeted tracks.

Note: The default setting may cause the targeted tracks to "jump" when the physical knob is not aligned with the targeted track. This can be prevented by enabling the "PickupValues" option. Please refer to the config.


## Playlist / Pianoroll controls

Note: The nanometer script treats the playlist functions as an individual mode. While the playlist control mode is active, the mixer and channelrack controls will be disabled. You can easily switch between the modes by pressing the CYCLE button.

### Selecting patterns

Press the PREV/NEXT TRACK buttons to step between patterns in the pattern panel / picker panel.

### Open the Pianoroll

Press SET MARKER to toggle the pianoroll window on or off.

### Adding & deleting markers

Hold down CYCLE and press SET MARKER to add a new marker at the current position in the playlist. If the current position already has a marker, it will be deleted instead.

### Scrolling between markers

Press the PREV/NEXT MARKER buttons to move the playhead between any markers present in the playlist. If there are no markers, the playhead will move to the previous or next bar instead.

### Zooming horizontally and vertically

Move the slider in the first control group to zoom horizontally in/out of the playlist view. The slider in the second control group will zoom vertically.

**Hint:** Both sliders can be moved simultaneously to zoom horizontally and vertically at the same time!

### Adjust the tempo

The knob in the first control group can be used to adjust the tempo from 80 to 206 BPM in 1 BPM steps. The range can be changed in the config. This function is also affected by the "PickupValues" option. Please refer to the config.
