![image](https://github.com/user-attachments/assets/3434d059-7f8b-4aa9-8dd0-fa4d5ea94db2)

# Hello and Welcome to the Oasis Driver for Windows Mixed Reality documentation.

Oasis is a Windows 11 and Linux driver for SteamVR for VR headsets of the Windows Mixed Reality family, such as the HP Reverb, Samsung Odyssey, Lenovo Explorer, or Dell Visor. This driver does not require the Mixed Reality Portal application and is therefore compatible with the latest versions of Windows 11 (24H2 and future).

The driver offers full headset and motion controller tracking as well as a native SteamVR rendering pipeline. It can run OpenVR and OpenXR applications through SteamVR.

**----> [OFFICIAL STEAM STORE PAGE](https://store.steampowered.com/app/3824490/Oasis_Driver_for_Windows_Mixed_Reality/) <----**

**----> [OFFICIAL DISCUSSIONS FORUM](https://steamcommunity.com/app/3824490/discussions/0/) <----**

If you are here, then you are most likely looking for one of the following things:

- **QUICKSTART INSTRUCTIONS DIRECTLY BELOW**.
- Detailed instructions to run the [[Procedure to unlock headset and controllers for Oasis]].
- Documentation for the various [[Settings]] for the driver.
- You are having issues and need to run through the [[Troubleshooting Guide]].
- You are looking for answers to the [[Frequently Asked Questions]].
<br><br><br>
- <u>You have exhausted all of the resources above</u>, and you are [filing a bug](../issues).
  - Most issues are user errors or misconfigurations and not actual bugs. Use the resources above to resolve these issues.
  - Really, please, do not waste my time by skipping the documentation and [[Troubleshooting Guide]]. The answer you are looking for is likely already there.

# Donations

**Oasis:** Donations are welcome and totally optional. You may use [GitHub sponsorship](https://github.com/sponsors/mbucchia) or [Ko-fi](https://ko-fi.com/mbucchia#) to make a donation. Thanks!

**Linux support** developed with [Ignition](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fgithub.com%2FBnuuySolutions%2FIgnition). Credits to [Bnuuy Solutions](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fbnuuy.solutions%2F) and [Supremium](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fgithub.com%2FRealSupremium), please seek their respective GitHub sponsors/Patreon to make a donation!

# Quickstart for Windows

## Prerequisites

Before you get started, it is important to understand the following:
- **Mixed Reality Portal** is not needed and will not do anything.
- **Windows Mixed Reality for SteamVR** (Steam store) is not needed and will not do anything.
- **OpenXR (and OpenXR Tools) for Windows Mixed Reality** (Microsoft store) is not needed and will not do anything.
- Headset companion apps, such as the Mixed Reality Headset or HP Reverb G2 VR Headset Setup (Microsoft Store) are not needed and will not function.

You **don't need** to uninstall the above in order to use Oasis. You will need to install [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) from Steam if you don't already have it.

The combination of GPU/drivers/Windows version can be a bit complex, below is a table to help understand what is supported.

| | Windows 10 | Windows 11<br>(23H2 & below) | Windows 11<br>(24H2 & above) | Notes |
| ---: | :-: | :-: | :-: | --- |
| Nvidia GPU | ❌ | ✅ | ✅ | On Windows 10, Nvidia GPUs will often crash due to a WDDM issue |
| AMD GPU | ❌ | ❌ | ✅ | - Requires RX5000 or higher<br>-  Prior to Windows 11 24H2, the AMD driver blocks Oasis to allow Mixed Reality Portal<br>- 60Hz mode is not supported<br>- See [list of supported driver versions](../wiki/Known-Issues#incorrect-driver) |
| Intel GPU | ❌ | ❌ | ❌ | |

## Installation procedure

1) **If you are running Windows 11 23H2**, [disable the Mixed Reality device in Device Manager](../wiki/Using-with-older-versions-of-Windows) to avoid interference. You may re-enable it later if you choose to not use Oasis. **If you are running 24H2 or newer, do not disable anything.**

2) Install [Oasis Driver for Windows Mixed Reality](https://store.steampowered.com/app/3824490/Oasis_Driver_for_Windows_Mixed_Reality/).

3) If your headset does not have a built-in Bluetooth receiver, pair your motion controllers using [Windows settings](../wiki/Pairing-Motion-Controllers). If you don't have motion controllers, you can skip this step.

4) Run the [unlock procedure](../wiki/Procedure-to-unlock-headset-and-controllers-for-Oasis).

    The most common issue you might encounter here is: "Unexpected error while opening MR USB device: 6". This means Mixed Reality Portal (on older Windows 11) is interfering. This means you missed step 1) above.

5) Run the [Room Setup](../wiki/Setting-up-tracking).

    The most common issue you might encounter above is a random crash(!) after a few seconds... This is a common issue after first setup. If you encounter this issue, please delete the `C:\ProgramData\WindowsHolographicDevices` and `%LocalAppData%\WindowsHolographicDevices` folders as explained [here](../wiki/Troubleshooting-Guide#clearing-environment-data).

# Quickstart for Linux/SteamOS

## Prerequisites

There are a lot of variations on Linux, and I am not going to document them all. I have personally tested:

- Ubuntu 24.04 + X11 + AMD GPU + HP Reverb G2
- Ubuntu 24.04 + X11 + Nvidia GPU + Samsung Odyssey+
- (Steam Deck) SteamOS + X11 + Acer AH101 / Samsung Odyssey+
- (Steam Machine) SteamOS + X11 + Acer AH101 / Samsung Odyssey+

I had no success with Wayland, but other users did. Common issues are outdated Mesa drivers.

You will need to install [SteamVR](https://store.steampowered.com/app/250820/SteamVR/) from Steam if you don't already have it.

### SteamOS

I was able to use Oasis on a Steam Machine, with the following caveats:

- You must use Desktop mode
- You must toggle **Developer Mode** and switch Desktop mode to X11 (_Steam Settings_ -> _Developer_ -> _Use Legacy X11 Desktop Mode_)

## Installation procedure

1) **YOU DO NOT NEED TO INSTALL IGNITION SEPARATELY - OASIS COMES WITH IGNITION PACKAGED AND READY TO USE!**

2) Install [Oasis Driver for Windows Mixed Reality](https://store.steampowered.com/app/3824490/Oasis_Driver_for_Windows_Mixed_Reality/).

3) Add the `70-wmr.rules` file found at the root of Oasis to your udev configuration (make sure to reload the udev rules and unplug/re-plug your headset after).

4) If your headset does not have a built-in Bluetooth receiver, pair your motion controllers with your OS. If you don't have motion controllers, you can skip this step.

5) If your headset has a built-in Bluetooth receiver, run the pairing tool. In the Steam Library, locate the "Oasis Driver for Windows Mixed Reality" application, and press Launch. Select "Launch to pair motion controllers on Samsung Odyssey+, HP Reverb and HP Reverb G2" and press Play. It works similarly to the controller part of the [unlock on Windows](../wiki/Pairing-Motion-Controllers). If you don't have motion controllers, you can skip this step.

    If the option to "Launch to pair motion controllers on Samsung Odyssey+, HP Reverb and HP Reverb G2" is not presented to you, go to Properties of "Oasis Driver for Windows Mixed Reality" and under "General" change "Selected Launch Option" to "Ask when starting game".

    Note: On first run, a dialog "Wine Mono Install" will pop up, you may click Cancel to dismiss it.

6) Run the [Room Setup](../wiki/Setting-up-tracking).

## Special Thanks

Credit for Linux support goes to [Bnuuy Solutions](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fbnuuy.solutions%2F) for developing the [Ignition](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fgithub.com%2FBnuuySolutions%2FIgnition) project to run SteamVR Windows drivers on Linux and to [Supremium](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fgithub.com%2FRealSupremium) for writing missing USB support in Wine as well as bring-up support for Oasis!