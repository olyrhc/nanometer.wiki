# Welcome to the nanometer wiki!

## Introduction

**nanometer** is a Python script designed for **FL Studio 20.7.3 and later**. Its purpose is to transform the **Korg nanoKONTROL2** MIDI controller into a multi-functional control surface that controls not only the mixer but also several other areas of FL Studio.

The script also mirrors FL Studio’s mixer peak meter by rapidly toggling the nanoKONTROL2’s illuminated buttons. This creates a cohesive visual light-based peak meter. While primarily aesthetic, it is designed to reflect the audio signal as accurately as possible.

---

## Prerequisites

Before installing and using **nanometer**, the **Korg nanoKONTROL2** must be properly prepared with both the required USB driver and the correct scene-data configuration.

If you have **not** previously installed the **KORG nanoKONTROL2 USB-MIDI driver** *and* the **Korg Kontrol Editor**, download and install both before continuing:  
- Driver → https://www.korg.com/us/support/download/product/1/285/  
- Kontrol Editor → https://www.korg.com/us/support/download/product/1/133/

The nanometer script package contains three files:

• `device_nanoKONTROL2.py` → main script  
• `config.py` → configuration script  
• `nanometer.nktrl2_data` → scene-data file for Korg Kontrol Editor

Before installing the script itself, your nanoKONTROL2 must be configured to use the included scene-data.

Open the included `nanometer.nktrl2_data` file in the Korg Kontrol Editor and write the scene-data to your device.  
Detailed steps are available here: https://github.com/olyrhc/nanometer/wiki/Scene-data-setup  

⚠️ **Note:**  
• Installing the scene-data file is **required** — the script will not operate correctly without it.  

💡 **Tip:**  
• Writing the scene-data will overwrite any existing configuration. Make a backup beforehand if you want to restore your previous layout.

## Installation

Installation of the script itself is done by copying (or drag & drop) the folder **`KORG nanoKONTROL2`** (containing both `.py` files) into FL Studio’s user-data Hardware directory:

• **Windows:**  
`%username%\Documents\Image-Line\FL Studio\Settings\Hardware\`

• **macOS:**  
`~/Library/Preferences/Image-Line/FL Studio/Settings/Hardware/`

### Assigning the script in FL Studio

1. Launch FL Studio  
2. Go to **Options → MIDI settings**  
3. In **Output**, select *nanoKONTROL2* and assign a **unique Port**  
![](images/settings_output.png)

4. In **Input**, select *nanoKONTROL2* using the **SAME Port**  
![](images/settings_input.png)

5. Under **Controller type**, select:  
`nanometer (KORG nanoKONTROL2)`  
![](images/settings_controltype.png)

6. Ensure the device is **enabled (green indicator)**  
![](images/settings_enable.png)

If set correctly, your setup should look like this:  
![](images/settings_finished.png)

7. Press **Refresh device list**  
8. Close the window

Play audio in FL Studio and confirm that the nanoKONTROL2 lights respond.

💡 **Tip:**  
• Ensure the script port number is the same for both input/output and not shared with other devices  
• User-data directory may vary depending on FL Studio installation or OS settings  

---

## Peak meter lights

The nanoKONTROL2 features three horizontal rows of illuminated buttons: ![SOLO](images/solo_button.png), ![MUTE](images/mute_button.png) and ![REC](images/rec_button.png). Nanometer uses these to create peak-meter style lightbars.

### Light behavior

| Audio type | Lightbars used | Row |
|------------|----------------|-----|
| Stereo     | Two            | ![SOLO](images/solo_button.png) (left) + ![REC](images/rec_button.png) (right) |
| Mono       | One            | ![MUTE](images/mute_button.png) |

If the audio signal exceeds **0 dB (clipping)**, the last button in the row remains lit for approximately **2–3 seconds**.

💡 **Tip:** You can customize these behaviors in the Configuration:  
• Enable the [BigMeter](/olyrhc/nanometer/wiki/Config#BigMeter) option to merge all rows into a single light bar  
• Enable the [ReversePeak](/olyrhc/nanometer/wiki/Config#ReversePeak) option to reverse the direction of the light bar  
• Enable the [PlayingOnly](/olyrhc/nanometer/wiki/Config#PlayingOnly) option to to have the peak meter respond only in Pattern or Song mode  
• Change the monitored sound-source with the [SelectedPeak](/olyrhc/nanometer/wiki/Config#SelectedPeak) option  
• Disable the clipping indicator with the [Clipping](/olyrhc/nanometer/wiki/Config#Clipping) option  
• Disable the peak meter altogether with the [PeakMeter](/olyrhc/nanometer/wiki/Config#Clipping) option

---

## Transport-buttons

The transport buttons directly trigger FL Studio playback functions:

• ![](images/rewind_button.png) REWIND  
• ![](images/forward_button.png) FAST FORWARD  
• ![](images/stop_button.png) STOP  
• ![](images/play_button.png) PLAY  
• ![](images/record_button.png) RECORD  

From v1.2, the ![PLAY](images/play_button.png) button flashes in tempo-sync.  
This can be reverted using the [PlayBlinkTempo](/olyrhc/nanometer/wiki/Config#PlayBlinkTempo) configuration option.

### Pattern or song mode

Hold ![STOP](images/stop_button.png) for 1 second to toggle between Pattern and Song mode.

### Metronome

Hold ![PLAY](images/play_button.png) for ~1 second to toggle the metronome.

### Quick save

Hold ![CYCLE](images/cycle_button.png) and press ![RECORD](images/record_button.png).  
The button will flash three times to confirm the save.

---

## Pause state

If both FL Studio and the nanoKONTROL2 remain inactive for at least **5 minutes**, nanometer enters **Pause state**, during which the three rows of buttons animate randomly until activity resumes.

💡 **Tip:**  
• Adjust the inactivity time using the [SleepTimer](/olyrhc/nanometer/wiki/Config#SleepTimer) configuration option.

---

## Control modes

nanometer features three primary control modes:

1. Mixer mode (default)
2. Channelrack mode
3. Playlist mode

Switch modes by pressing the ![CYCLE](images/cycle_button.png) button. Each press will switch to the next mode, i.e. "Mixer"→"Channelrack"→"Playlist" and then restart from Mixer again.

The transport buttons flash to indicate the active mode:

• 1 flashing button = Mixer mode  
• 2 flashing buttons = Channelrack mode  
• 3 flashing buttons = Playlist mode  

💡 **Tip:**  
You can customize these behaviors in the Configuration:  
• Disable the [Mixer mode](/olyrhc/nanometer/wiki/Config#MixerMode).  
• Disable the [Channelrack mode](/olyrhc/nanometer/wiki/Config#ChannelrackMode).  
• Disable the [Playlist mode](/olyrhc/nanometer/wiki/Config#PlaylistMode).  
• Enable the optional fourth [Controller Link mode](/olyrhc/nanometer/wiki/Config#ControllerLinkMode).  
• Disable the flashing effect of the transport buttons with the [ModeBlink](/olyrhc/nanometer/wiki/Config#ModeBlink) option.

---

## Mixer mode

Nanometer provides full control over **all mixer insert tracks**, including the **Master** track.  
The nanoKONTROL2 includes **8 control groups**, each containing:

• 1 volume slider  
• 1 pan knob  
• 3 buttons (![SOLO](images/solo_button.png), ![MUTE](images/mute_button.png) and ![REC](images/rec_button.png))  

At startup, groups control **insert tracks 1–8** in the mixer.

### Moving controlled tracks

Controlled tracks are visually marked using a **red rectangle** (FL Studio 20.9+) or **green tint** (older versions).

Use ![The MARKER buttons](images/marker_buttons.png) to move the rectangle (i.e. change which 8 tracks are controlled).

Click any track and press ![SET](images/set_button.png) to move the rectangle to that track.

💡 **Tip:**  
• Older versions of FL Studio + nanometer use green tinted tracks  
• Tint may affect saved project colors — see the [FAQ](/olyrhc/nanometer/wiki/FAQ)

### Locking the master track

Hold ![CYCLE](images/cycle_button.png) and press ![SET](images/set_button.png) to lock/assign the master track to the first control group. Any subsequent moving of the controlled tracks will only move the tracks assigned to control groups 2 to 8. To remove the lock, hold ![CYCLE](images/cycle_button.png) and press ![SET](images/set_button.png) again.

### Selecting tracks
There are two ways you can select tracks:

1. Use ![PREV/NEXT TRACK](images/track_buttons.png) buttons to select the previous or next track.  
2. Pressing one of the ![REC](images/rec_button.png) buttons will select the track of the corresponding group.

💡 **Tip:**  
You can customize these behaviors in the Configuration:  
• The [TrackRangeOnly](/olyrhc/nanometer/wiki/Config#TrackRangeOnly) option limits the selection to tracks within the red rectangle  
• The [ArmedTracks](/olyrhc/nanometer/wiki/Config#ArmedTracks) option switches REC into arm-mode  
• The [MultiSelect](/olyrhc/nanometer/wiki/Config#MultiSelect) option enables multi-track selection  

### Volume and pan controls

The sliders on the nanoKONTROL2 control the volume of the corresponding mixer tracks inside the red-highlighted mixer area. Likewise, the knobs adjust the panning for those same tracks. Holding the ![CYCLE](images/cycle_button.png) button while turning the knobs will control **Stereo separation** instead of panning.  

⚠️ **Note:**  
• Only works only when the knobs are **not** [linked](/olyrhc/nanometer/wiki#controller-linking) to anything in FL Studio.  

💡 **Tip:**  
• **Pickup mode** is supported if it's enabled in FL Studio's settings (requires **FL Studio v20.9+**).

### Multi volume control

The script also makes it possible to control multiple tracks at the same time.  
To do this:

1. **Select multiple tracks** anywhere in the mixer by either:  
   - `Control+Shift click` on the tracks, or  
   - Using the ![REC](images/rec_button.png) buttons  
⚠️ This only works if the [MultiSelect](/olyrhc/nanometer/wiki/Config#MultiSelect) option is enabled.

2. Once your tracks are selected, moving **any** slider on the `nanoKontrol2` will adjust **all selected tracks simultaneously**.

To preserve the relative volume differences between multiple tracks, hold down the ![SET](images/set_button.png) button while adjusting the faders. This stops the faders as soon as the loudest track reaches its maximum of **+5.6 dB**.

💡 **Tip:**  
• Enable the [PreserveMixDiff](/olyrhc/nanometer/wiki/Config#PreserveMixDiff) option to make preserving volume differences automatic, so you don’t need to hold the ![SET](images/set_button.png) button.

### Volume fine tuning

Fine-tune the volume of the currently selected track or group of tracks.  
From version **1.4**, you can also fine-tune the volume of the eight controlled mixer tracks.

- For the selected track(s):  
  Hold the ![SET MARKER](images/set_button.png) button and press the ![PREV/NEXT TRACK](images/track_buttons.png) buttons.  
- For the eight controlled tracks (v1.4+):  
  Hold the ![SET MARKER](images/set_button.png) button and move the slider in each corresponding control group.

⚠️ **Note:**  
• Volume adjustments are made in **0.1 dB steps**.  
• When fine-tuning selected tracks, the adjustments continue repeatedly as long as the buttons remain pressed.

💡 **Tip:**  
• Use fine-tuning to make precise volume adjustments without affecting other tracks.

### Solo and mute buttons

The ![SOLO](images/solo_button.png) and ![MUTE](images/mute_button.png) buttons toggle solo and mute for the corresponding mixer tracks in the **red-highlighted rectangle**. Each button lights up while its track is in the corresponding soloed or muted state.

⚠️ **Note:**  
• These buttons work only when the peak meter light bars are inactive.

💡 **Tip:**  
• Use the buttons to quickly isolate or silence tracks while mixing.

### Arming tracks

The script allows controlling the **arm switch** of each track.  
To enable arming (which replaces the default track-selection behavior):  
- Enable the [ArmedTracks](/olyrhc/nanometer/wiki/Config#ArmedTracks) option in the config.  
- Press the ![REC](images/rec_button.png) buttons to toggle arm on each track.

⚠️ **Note:**  
• Enabling arming disables normal track selection.

💡 **Tip:**  
• Use arming mode to quickly prepare multiple tracks for recording in Pattern or Song mode.

---

## Channel rack mode

The nanometer script treats the Channel Rack controls as a dedicated mode. While Channel Rack mode is active, the Mixer and Playlist controls are disabled.  

⚠️ **Note:**  
• You can switch between modes at any time by pressing the ![CYCLE](images/cycle_button.png) button.  

The Channel Rack can be controlled in two different ways:

1. **By selection**  
2. **By using the rectangle marker**

Both control methods belong to **Channel Rack mode** and determine how the nanoKONTROL2 interacts with channels.

Press the left-arrow ![TRACK](images/track_buttons.png) button to toggle between:

- **Selection-based Channel Rack control** (default)
- **Rectangle-based Channel Rack control**

⚠️ **Note:**  
• Selection-based behaviour is default but you can change it by enabling the [ChannelRectCtrl](/olyrhc/nanometer/wiki/Config#ChannelRectCtrl) option in the config.

### Channel rack controls overview

The table below shows how each hardware control behaves depending on whether **selection-based control** or **rectangle-based control** is active.

| Control | Channel selection control | Rectangle marker control |
|--------|---------------------------|--------------------------|
| ![PREV/NEXT MARKER](images/marker_buttons.png) | Changes the currently selected channel in the Channel Rack | Moves the rectangle marker up/down to target a different group of (up to 8) channels |
| Sliders | The first slider adjusts the **volume** of the selected channel | Adjusts the **volume** of each channel within the red rectangle |
| Knobs | The first 4 knobs adjusts channel-specific parameters (in order): **Pan**, **volume**, **mixer routing** and **pitch** for the selected channel | Adjusts the **panning** of each channel within the red rectangle |
| ![SOLO](images/solo_button.png) | The solo button in the 1st control group solos the selected channel | Solos the channel assigned to each control group within the red rectangle. |
| ![MUTE](images/mute_button.png) | The mute button in the 1st control group mutes the selected channel | Mutes the channel assigned to each control group within the red rectangle. |
| ![SET](images/set_button.png) | Toggles the window (* see below) of the selected channel | Moves the rectangle so it starts at the currently selected channel |

\* The toggled window depends on the channel type:

- **Plugin channel** → opens the **plugin window**  
  e.g. a generator plugin or instrument VST  

- **Sampler channel** → opens the **sampler window**  
  e.g. any audio sample loaded into the Channel Rack  

- **Automation channel** → opens the **automation editor**  
  edits the automation clip’s shape and points


⚠️ **Note:**  
• While rectangle-based control is active, selection-based channel adjustments are disabled to ensure all controls are dedicated to the channels inside the rectangle.

💡 **Tip:**  
• Selection-based control is ideal for detailed sound design and routing, while rectangle-based control excels at balancing levels or stereo placement across multiple channels.

---

## Playlist mode

The nanometer script treats the Playlist controls as a dedicated mode. While Playlist mode is active, the Mixer and Channel Rack controls are disabled.

⚠️ **Note:**  
• You can switch between modes at any time by pressing the ![CYCLE](images/cycle_button.png) button.

### Selecting patterns

Press the ![PREV/NEXT TRACK](images/track_buttons.png) buttons to step through patterns in the **Pattern Picker / Pattern Panel**.

💡 Tip:  
• This allows you to quickly change the active pattern without using the mouse.

### Opening the piano roll

Press ![SET](images/set_button.png) to toggle the **Piano Roll** window for the currently selected pattern.

- Press once to open  
- Press again to close

### Adding and deleting markers

Hold ![CYCLE](images/cycle_button.png) and press ![SET MARKER](images/set_button.png) to manage Playlist markers at the current playhead position:

- If no marker exists → a **new marker is added**
- If a marker already exists → the **marker is removed**

💡 **Tip:**  
• This toggle makes it quick and easy to add or remove markers, streamlining marker management in the Playlist.

### Scrolling between markers

Press the ![PREV/NEXT MARKER](images/marker_buttons.png) buttons to move the playhead between markers in the Playlist.

- If markers exist → jumps to the **previous or next marker**
- If no markers exist → moves to the **previous or next bar**

💡 **Tip:**  
• Markers are useful for navigating large arrangements and jumping between song sections during playback.

### Zooming horizontally and vertically

Use the sliders to control the Playlist zoom level:

- **First control group slider:** zooms **horizontally** (time axis)
- **Second control group slider:** zooms **vertically** (track height)

💡 **Tip:**  
• Both sliders can be moved simultaneously to zoom horizontally and vertically at the same time.

### Adjusting the tempo

The knob in the **first control group** adjusts the project tempo:

- Default range: **80–205 BPM**
- Changes the global project tempo and takes effect immediately during playback

Turn the knob until it reaches the pickup point where it begins affecting the tempo.

⚠️ **Note:**  
• The tempo knob always uses **pickup mode**, regardless of the MIDI pickup setting in FL Studio.  
• The default range can be changed with the [TempoBase](/olyrhc/nanometer/wiki/Config#TempoBase) option in the config.

---

## Controller linking

The nanometer script fully supports [FL Studio's controller linking](https://www.image-line.com/fl-studio-learning/fl-studio-online-manual/html/automation_linking.htm) feature.  

By default, the ![SOLO](images/solo_button.png), ![MUTE](images/mute_button.png), ![REC](images/rec_button.png) buttons, as well as the **sliders** and **knobs**, can be linked in three ways:

1. **Indirectly** (default method)  
   - Hold down ![CYCLE](images/cycle_button.png) and press or move the desired button, slider, or knob simultaneously.  
   - FL Studio will pick up its MIDI-CC and allow you to link it.  
   - This is the standard way the script handles linking from the mixer, channel rack, or playlist mode.

2. **Controller Link Mode** (_optional, disabled by default_)   
   - Controller Link Mode provides an **extra mode** where all linking is performed separately from the other modes.
   - To enable it, see the [ControllerLinkMode](/olyrhc/nanometer/wiki/Config#ControllerLinkMode) config option.
   - Read more in the [Controller Link Mode](#controller-link-mode) section below.

3. **Direct linking** (_v1.4+, disabled by default_)  
   - Allows you to link buttons, sliders, or knobs globally in all modes.  
   - The link **overrides the control's previous function** in any mode.  
   - This is disabled by default as it can interfere with normal script functionality. Enable via the [LinkOverriding](/olyrhc/nanometer/wiki/Config#TranspBtnLink) option in the config.  
   - Transport buttons can also be linked, but are disabled by default to prevent accidental linking. Enable them in the config via [TranspBtnLink](/olyrhc/nanometer/wiki/Config#TranspBtnLink).
   - ⚠️ It is **not recommended** for general use, as it can interfere with the normal operation of the script. Use this feature **at your own risk**!

### Controller link mode

The nanometer script treats the Controller Link Mode controls as a dedicated mode. While Controller Link Mode mode is active, the Mixer, Channel Rack and Playlist controls are disabled.

⚠️ **Note:**  
• You can switch between modes at any time by pressing the ![CYCLE](images/cycle_button.png) button.

While in Controller Link Mode, all Solo/Mute/Rec buttons, knobs and sliders are **unassigned by default**. Once linked, they send MIDI-CC directly and remain active as long as you stay in this mode.  

#### Navigate channels in the Channel Rack

Use the PREV/NEXT MARKER buttons to step through channels in the Channel Rack. This makes it easier to work with linked controls without having to manually select channels with the mouse.

#### Assign last tweaked control

This allows you to link any parameter in FL Studio—such as a control on an instrument, effect, plugin, or automation—to a button, knob, or slider on the nanoKONTROL2.

**How it works:**

1. **Tweak a control in FL Studio**  
   - Move or adjust the parameter (on an instrument, effect, plugin, or automation) you want to control so it becomes the *last tweaked control*.
2. **Assign it on the nanoKONTROL2**  
   - Press and hold ![SET](images/set_button.png)  
   - Press or move the desired Solo/Mute/Rec-button, knob, or slider  
   - The selected FL Studio parameter is now mapped to that control.
3. **Confirmation**  
   - The ![RECORD](images/record_button.png) light flashes briefly when the assignment is successful.

💡 **Tip:**  
• Use Controller Link Mode to quickly assign and manage links directly from the nanoKONTROL2, reducing mouse usage and speeding up workflow.

---

## Problems?

Please check the FAQ:  
https://github.com/olyrhc/nanometer/wiki/FAQ
