Settings are available through the SteamVR Settings menu, under the Windows Mixed Reality section.

# Basic Settings

<img width="804" height="543" alt="image" src="https://github.com/user-attachments/assets/baed6d94-9919-4d92-8e4f-dcd7ff2622a5" />

## Clear Environment Data

This option can be used to reset the spatial tracking data (how the tracking "learns" your room), similar to the option with the same name under the original Windows Mixed Reality implementation. This option shall be used when experiencing issues with tracking or when making significant alterations to the room environment (eg: changing orientation of the desk, moving furnitures). **This option requires restarting SteamVR and performing the [Room Setup](../wiki/Setting-up-tracking) immediately after.**

## Reset Room Anchors

This option can be used to reset the initial room position without losing spatial tracking data. This option shall be used when experiencing issues with the SteamVR chaperone (eg: position not remembered between launch of SteamVR). **This option requires to perform the [Room Setup](../wiki/Setting-up-tracking) immediately after.**

## Turn Off Controllers on Exit

This convenience option can be used to extend the duration before the controllers will shut themselves down after exiting SteamVR. The controllers will eventually turn off due to inactivity, even when this option is set to No.

## Emulate Oculus Touch Controller

This option can be used with games that do not support the Windows Mixed Reality motion controller buttons. It forces SteamVR to show your motion controllers as if they were Oculus Touch controllers (widely supported). On first generation Windows Mixed Reality controllers (with a trackpad), clicking on the left side of the trackpad simulates a press of the B/Y button, and clicking on the right side of the trackpad simulates a press of the A/X button. **This option requires restarting SteamVR.**

## Use Windows button

This option lets you pick how to bring the SteamVR Dashboard, either using the Windows key on the keyboard or the Windows button on the motion controllers.

## Using 1.2V Rechargeable Batteries

This option lets the driver scale the state-of-charge of the motion controllers batteries when rechargeable 1.2V batteries are in use.

## Vibration Strength

This option lets the user attenuate the motion controller haptics (vibration) effects.

## Brightness

This option allows overriding the brightness via software gamma correction.

## Use Proximity Sensor (Presence)

This option enables passing "user presence" to applications (whether the user is wearing the headset). Some applications may use the user presence to automatically pause the game or for certain gameplay elements. **This option requires restarting SteamVR.**

## Distortion Fix

This option allow the user to manually correct "cross-eye" distortion issue or incorrect "eye height" issue. Slowly adjust the value(s) until your vision and comfort improve. **Should be kept on Automatic if unsure.**

## Use Eye Tracking

This option - **only useful with HP Reverb G2 Omnicept** - can be used to turn off eye tracking. This can be useful if experiencing crashes when eye tracking is available with your headset. **This option requires restarting SteamVR.**

## Use App Transition Sound

This option enables playing the original Mixed Reality Portal sound effect when starting a VR application.

# Advanced Settings

**These settings are for expert users. Do not modify them if unsure. Do not blindly follow online videos and tutorials.**

To unlock the settings, you must toggle "Advanced Settings" to "Show" in the bottom left corner.

## Color Correction Mode - Advanced

This option allows overriding the gamma correction of individual Red-Green-Blue channels.

## Horizontal & Vertical FOV Tangents

This option can be used to reduce FOV (and therefore rendering resolution). It will result in immersion being diminished due to the narrower FOV, with potential improvements in performance. **This option requires restarting SteamVR.**

## Use Hidden Area Mesh

This option can be used to turn off the hidden area mesh (masked off region that is not seen due to optics distortion). It can be used when recording gameplay videos and you wish to see the whole screen in the recordings. **This option requires restarting SteamVR.**

## Hidden Area Mesh Scale

This option is only visible when "Use Hidden Area Mesh" is set to Yes. It can be used to shrink or enlarge the size of the hidden area mesh, for example when using a non-standard FOV gasket with your headset. **This option requires restarting SteamVR.**

## IPD Adjustment

This option allows the user to specify an Inter-Pupil Distance manually in order to improve perception (such as the "world scale").

## Chromatic Aberration Correction

This option can be used to alter the chromatic correction per channel, as described in [this tutorial](https://www.mtbs3d.com/articles/editorial/22920-guide-how-to-test-and-fix-chromatic-aberration-on-wmr-vr-headsets.html).

## Force 3DoF Mode

This option disables positional tracking of the headset, and only uses rotational tracking. **This option disables the use of motion controllers.**

## Room View ICD Adjustment

This option allows to change the world scale for the passthrough cameras. **This option requires restarting SteamVR.**