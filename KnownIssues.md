# Known Issues

## Configuring MPE

Setting up MPE is a bit tricky. So, here are some things to check to make it work with e.g. Push 3, Exquise and Generic Flexi.

### Bitwig

In the Inspector Panel of track which contains the MPE device to be played make sure that the following settings are made:

* Channel: All -> Same
* P.Bend: -> Expr. (enabled) -24 24
* For VST3 plugins make sure that MPE is enabled in the Inspector Panel of the device and in the device itself.

### Reaper

* Make sure that the pitch bend range of the MPE capable plugin is set to the same value as on the controller (e.g. 24).
* Ensure that all input MIDI channels from the controller are routed to the track.

## Windows

* You might get the following error on Windows: **Could not open MIDI output. There is not enough Memory for this Task**. This error means that Windows cannot open the device since another process already opened it. Check if you have accidently assigned it to another script or any MIDI tool which is runing in the background. If it is a Native Instruments device also check if the NI background services work correctly.

## Windows 11 on ARM

I tested all devices which are supported by DrivenByMoss on Windows 11 on ARM. Here are the results.

### Fully working devices

* Ableton: Push 1-3
*	Akai: APC 40 Mk 1 / Mk 2, APCmini Mk 1 / Mk 2, Fire
* Arturia: Beatstep (template needs to be installed from a x64 machine)
* Electra One
* ESI Xjam
* Faderfox EC4
* Generic Flexi
* Mackie HUI/MCU: Depends on if the specific device needs a MIDI driver or not (class compliant), e.g. Behringer X-Touch works fine
* Native Instruments Komplete Kontrol Mk 3
*	Novation: Launchkey Mini mk3, Launchkey mk3, LaunchControl XL, Launchpad, SL Mk 1 / Mk 2 / Mk 3
* OXI One
*	Yaeltex TURN

### No MIDI drivers

The following devices miss MIDI drivers and therefore do not work.

* Akai MPC Live I/II, One, X, Force
*	Native Instruments Kontrol Mk 1, Kontrol Mk 2 / A-series, M32, Maschine Mk 2/3, Studio, Maschine+, JAM, Mikro Mk3

### Needs a MIDI Input

The following extensions do need a MIDI input port to work. So far I could not find a virtual MIDI driver (if there is one please tell me).
As a workaround connect any MIDI device which features a MIDI input port (and you don't need) and use this MIDI input port.

*	Gamepad
*	OSC

## Bitwig Studio

* Novation SL MkIII: If the keyboard is transposed the pressed notes are off for the light guide.
* User Parameters cannot be reset
* If you are wondering where the document settings are: open the right hand pane (which contains the browser as well) and select the pane "Studio I/O" on the bottom. Then click the little arrow before the script name to reveal the document settings. These settings are stored with every project individually.

## Cockos Reaper

### Limitations

DrivenByMoss is developed for Bitwig Studio. Bitwig has several concepts, which are not available in Reaper, e.g. Scenes, Clips and User parameters. 

* Since Reaper does not have specific track types FX Track Banks do not appear (or cannot be selected) on the devices. E.g. in Generic Flexi the *FX Track* actions do nothing. Furthermore, options to in-/exclude FX tracks have no effect.
* The metronome volume text description is not updated (always shows -6.0dB).
* Automation Touch mode: To end the automation of sends and FX parameters Reaper needs to be informed when a knob is released. Therefore, this requires a controller with touch-sensitive knobs. Use Latch mode with all other controllers.
* The first instrument and the ReaEQ of a track are not found if they are located in an FX container (limitation of the Reaper API).
* Modulated values are only available for FX parameters but not for volume, panorama and sends. If a parameter, which is mapped to an FX container, is modulated, the container parameter still displays the modulated value.
* Disabled envelope automations are still sent to the device (since the bypass info can currently only be retrieved via the envelope chunk which has a bad performance impact).

### Workarounds

For some limitations there are workarounds available:

* The Groove settings allow to dis-/enable the arrange swing grid and set the amount.
* **Browser**: A popup browser is available for devices and Reaper device presets. A browser window is simulated in Reaper. Filter columns of this browser can be hidden with the menu in the window. All filter columns for presets are hidden by default since they have no function. Preference settings for plugin types are applied from the settings in the Reaper browser as well as smart folders.
* **Clips**: Clips are track media items on the timeline. Triggering a clip starts the playback at the position of the media item start. There are no alternative launching options (ALT option in Bitwig). A clip is indicated as playing when the play cursor is in the range of the clip and playback is active. It is indicated as recording if additionally recording is active and the track is armed. Since an empty slot has no position, it uses the range of the region marker with the same index to indicate recording.
* **Scenes**: Scenes are emulated by range markers. Starting the n-th Scene triggers playback from the start of the n-th range marker. *Creating a scene* is emulated by inserting a new region marker after the last region marker in the project (or at the beginning of the project if there is no region marker yet). The length is taken from the *new clip length* setting. *Duplicating a scene* is emulated by duplicating all clips in the time range of the region. The new clips are inserted after the current region (all other clips are moved back) and a new region is created for duplicated clips. *Creating scene from playing clips* is emulated by duplicating the the region which contains the edit cursor (if any). For smooth transitions between scene switches activate the option *Smooth Seeking (seeks at end of measure)* in the Options menu of Reaper. In Reapers' preference dialog in the *Audio* section there is a sub-section called *Seeking*. In its' setting page there is the option *Do not change playback position immediately when seeking (smooth seek)* which is identicial to the option in the Options menu. If enabled there is a refinement to choose to switch on measure or enable *Play to next project marker, ...*.
* **Project / Track Parameters**: Since Bitwig 5, user parameters are replaced by Project parameters. Furthermore, track remote parameters are introduced as well. On devices which support project remotes (previously User Parameters), these control the Master FX parameters in Reaper. If a Project Remotes mode is active and a new Track FX parameter is added, the user mode must be left and reentered to make the parameter work.
* **FX containers**: The devices in an FX container are available as a device chain with the name *FX*. On the Push select the container, press *Chains* and then *FX* to show its devices. If the container is empty, the browser is opened to add a device. Press *Up* to leave the container. With all other controllers click on a device in the container in Reaper to show the devices of the container on the controller. Containers in containers are supported as well.
* **Parameter modulation**: If an FX parameter is modulated in Reaper (*Param - Parameter modulation/MIDI link* in the FX window), the controller displays and changes the *baseline value* of the parameter. If the parameter has an active envelope, the value of the envelope is displayed instead. The modulated value is additionally displayed on the Push 2/3 (the filled part of the bar, the line is the baseline value) and with the level meters of the Kontrol Mk2. It is also sent via OSC (*modulatedValue*).
* **Crossfader**: On devices which support a crossfader it controls the 1st track FX parameter on the master track.
* **Layouts**: Switching to Arrange, Mix or Edit layout setting loads Screenset #01, #02 and #03 in Reaper.
* **Toggle Automation Editor Pane**: Maps to 'Envelope: Toggle show all active envelopes for all tracks' in Reaper.
* **Sequencer**: If a note is not perfectly on the grid it is drawn on the pad of the step in which it starts. It can be edited and deleted from there. If there are several notes with the same pitch in one step, all of them are deleted.
* **Panels/Mixer/Layouts**: The following Bitwig commands are mapped to the following Reaper actions:
  * **Toggle Automation Editor**: Envelope: Toggle show all active envelopes.
  * **Toggle Cue Marker Visibility**: Ruler: Display project regions/markers as gridlines in arrange view.
  * **Toggle Track Height**: View: Cycle track zoom between minimum, default, and maximum height (limit to 100%).
  * **Toggle Inspector**: View: Show track manager window.
  * **Toggle Browser Visibility**: Media explorer: Show/hide media explorer.
  * **Toggle Device Section Visibility**: Mixer: Toggle show FX inserts if space available.
  * **Toggle Sends Section Visibility**: Mixer: Toggle show sends if space available.
  * **Toggle IO Section Visibility**: Mixer: Toggle show FX parameters if space available.
  * **Select panel layout Arranger/Mixer/Edit/Play**: Screenset: Load window set #01/#02/#03/#04

### Further issues

* If you use Melda plugins, turn off GPU acceleration in the Melda plugin settings. Otherwise Reaper will crash.
* On Linux (Ubuntu) some Undo calls can freeze Reaper. E.g. I could reproduce that by simply creating a loop range and pressing Undo on the Launchpad. It does not happen if executed from inside Reaper. I tried to switch to calling the Undo-action instead of the API Undo-function but it has the same result. Since it hangs in the method call this looks like a Reaper bug to me.

<div style="page-break-after: always; visibility: hidden"> 
\pagebreak 
</div>
