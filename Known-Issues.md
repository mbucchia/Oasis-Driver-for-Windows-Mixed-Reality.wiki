# Stability / Crashes

## Recurring crash at start-up

**Problem**

SteamVR starts up and is usable for a few seconds, including display in the headset and tracking, but consistently crashes.

If your machine was upgraded from a version of Windows with the Mixed Reality Portal, there is a high chance that some stale data is present or corrupted. This issue may also happen if some corruption happens during the initial set-up process.

**Workaround**

This can be solved by [clearing the environment data](../wiki/Troubleshooting-Guide#clearing-environment-data), in particular solution 2 where you delete a folder manually, then re-running the Room Setup.

**Solution**

No further work planned. Detecting the corruption does not seem possible and preemptively deleting the environment data is detrimental to quality of tracking.

# AMD GPUs

## Incorrect Driver

**Problem**

The unlock procedure completes on my system with an AMD GPU, however SteamVR fails to start.

**Solution**

Install [AMD Adrenalin 25.9.2](https://drivers.amd.com/drivers/amd-software-adrenalin-edition-25.9.2-win10-win11-sep-rdna.exe) and not other version. AMD versioning scheme is odd, and some drivers are numbered 25.10.x but do not have the correct fix for Oasis.

## Cannot use 60Hz mode

**Problem**

Cannot select 60Hz mode in the _SteamVR Settings_, only 90Hz mode is available.

**Solution**

None. This issue has been reported to AMD and cannot be fixed by Oasis alone.

# Image distortion

## Cross-eye feeling, double vision, poor eye relief issue

**Problem**

On a minority number of units, due to specific factory calibrations, the stereoscopic distortion does not appear correct, causing a convergence issue for the user (and some discomfort). In layman's terms, the 3D image doesn't look right.

**Workaround**

Use the _SteamVR Settings_ -> _Windows Mixed Reality_ -> _Distortion Correction Right (Preferred)_ slider and slowly adjust the value until the issue disappears.

This workaround is effective for most users, but not all.

**Solution**

Under investigation. This issue is the result of some incorrect math (due to unknown/proprietary code in the original Windows Mixed Reality). The developer now has access to a loaner unit exhibiting this problem, and will attempt to understand its root cause.

## Visual artifacts/blocks [_HP Reverb G2 only_]

**Problem**

On a minority number of units, due to specific factory calibrations, lines or triangles are visible in the middle of the display or near the edges of the display.

**Workaround**

This issue can be worked around by toggling _SteamVR Settings_ -> _Show advanced settings_, then _Windows Mixed Reality_ -> _Use Hidden Area Mesh_ -> _Off_.

**Solution**

Under investigation. This issue is the result of the advanced distortion profile used on Reverb G2, where the distortion function does not diverge to infinity, but rather behave randomly outside of the distortion area. Such function is incompatible with the distortion model used by SteamVR. A workaround is already in place in the driver, reducing the likelihood of this issue, but not eliminating it.

# Video

## Starting SteamVR in 60Hz mode causes a crash

**Problem**

StreamVR crashes at startup or fails to initialize the display when 60Hz mode is selected.

**Workaround**

Switch the refresh rate to 90Hz for SteamVR to start, then the refresh rate can be changed (without a restart) to 60Hz.

**Solution**

None. The developer cannot reproduce the issue, but hopes to be able to dedicate some time to troubleshoot it in the future.

## Tearing at the middle/bottom of the screen

**Problem**

There is a visible tear of the screen, where one part of the screen seems to "lag" behind.

**Workaround**

Switch the refresh rate to 60Hz.

**Solution**

None. The developer cannot reproduce the issue, but hopes to be able to dedicate some time to troubleshoot it in the future.

## Hybrid GPU / Laptops

# Headset tracking

# Controllers

## Traking quality is poor, jittery

## Controller is paired in Windows but not detected by SteamVR

## Game does not receive button inputs

# Eye tracking

## Calibration cannot be completed [_HP Reverb G2 Omnicept only_]

**Problem**

The HP eye tracking calibration application does not enter VR properly, making it impossible to complete the eye tracking calibration procedure.

**Workaround**

Eye tracking is still functional in uncalibrated mode.

**Solution**

There is no solution at this time.



# Unlock procedure is stuck

The unlock procedure hangs forever after the message "Display EDID" or by repeating "Device does not need manual activation of the display". This issue has two main causes:
- Bad connection (sometimes USB, but mostly HDMI/DP) to the headset. Please try different USB port and display ports. Try removing hubs or adapters.
- Hybrid GPU (laptop). Make sure to change your laptop settings to use the "high performance" GPU for Oasis.

# Passthrough camera orientation is incorrect

This affects only late HP Reverb G2 v2 units. The passthrough cameras are incorrectly being displayed side-ways (rotated by 90 degrees). Please use [[Settings]] "Rotate Passthrough Cameras (HP Reverb G2 v2)" to correct the issue.

# Bluetooth limitations [NEW FEATURE IN PROGRESS]

Oasis does not support the built-in Bluetooth interface that was included with the Samsung Odyssey+, HP Reverb G1 and G2. Instead, Oasis will require that you use Windows Bluetooth in order to pair your motion controllers.

- if your computer already has built-in Bluetooth, you are fine.
- if you already have an add-on PCI Express or USB Bluetooth interface, you are fine.

If you have neither of the above, you can purchase a cheap USB Bluetooth dongle like this one ($10 in the US): https://a.co/d/5haSNGn

If you don't plan on using your motion controllers, you are also fine, Oasis will work without motion controllers.

# Room Setup

The original Mixed Reality Portal had what we call an "OOBE" (pronounced "ooo-bee"), or Out-Of-Box Experience. That was the phase during which you had to follow the tutorial, look around and aim at things. This phase was actually important to give a chance to the Mixed Reality driver to learn about your room as you followed the steps.

With SteamVR there is no such thing. When you first run the Oasis driver, it is highly encouraged that you take a moment look around the room to give a chance to the driver to learn about the room, and only then (after a minute or so of looking around), you shall proceed with the SteamVR "Room Setup", where you can calibrate your starting position, height, and create room boundaries.

# Driver does not load when set to 60 Hz

Unsure what is causing this for some people.

Close SteamVR entirely, then editing file `C:\Program Files (x86)\Steam\config\steamvr.vrsettings`.

Look for a line `"preferredRefreshRate" : 60,`, and delete this line.

# 60 Hz mode is not available with AMD GPUs

This is an issue in the AMD driver, please report it to AMD.

# HP Reverb G1 does not work with AMD GPUs

This is an issue in the AMD driver, please report it to AMD.

# View is slightly tilted

This happens sometimes at first run when the tracking doesn't do a good job at learning your room. This can be solved by [clearing the environment data](../wiki/Troubleshooting-Guide#clearing-environment-data) then re-running the Room Setup..

# Navigation in the dashboard doesn't use the joystick left/right

This affects only HP Reverb G2 Motion Controllers (the ones with the ABXY buttons). In the dashboard, the joystick cannot be used to scroll left and right. This issue already existed in the original Windows Mixed Reality for SteamVR driver. You can use the Trigger to "grab" and scroll left and right.
