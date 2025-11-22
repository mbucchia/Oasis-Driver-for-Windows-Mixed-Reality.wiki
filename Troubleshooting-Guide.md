# Checklist before beginning

**GO THROUGH ALL THESE STEPS BEFORE SEEKING SUPPORT.**

Making sure your configuration is supported:

- **My headset is a Windows Mixed Reality headset [listed here](https://learn.microsoft.com/en-us/windows/mixed-reality/enthusiast-guide/before-you-buy-faqs#technical-specifications).** Oasis does not work on non-WMR headsets.

- **My computer is equipped with an Nvidia or AMD graphics card.** Oasis does not support Intel graphic cards.</u>

- **My computer runs the latest Windows 11.** Developer does not provide support for non-current versions of Windows.

- **My Graphics Card driver is up-to-date.** Developer does not provide support for older drivers.

- **The "Oasis Driver for Windows Mixed Reality" application in Steam is up-to-date.** Developer does not provide support for older versions of the application.

- **SteamVR is up-to-date.** If running the SteamVR Beta, please opt-out of the Beta and try with the stable version.

- **My headset's USB is connected through USB 3.0.** If you don't use USB 3.0 your controllers will not be tracking!

- **Take a look at the [[Known Issues]].** Some issues are already documented and being worked on. Please use patience.

Quick steps that resolve 99% of the issues:

- **I have restarted the computer**. This solves the majority of problems.

- **I have (re)run the [[Procedure to unlock headset and controllers for Oasis]]**. Always try re-running the unlock procedure in case of issues.

- **I have (re)done [[Pairing Motion Controllers]].**

- **I have done Clearing Environment Data in the [[Settings]] and re-done [[Setting up tracking]].**

# Take a look at the [Steam forum](https://steamcommunity.com/app/3824490/discussions/0/)

The [Steam discussions forum](https://steamcommunity.com/app/3824490/discussions/0/) should be filled with other users sharing their experience, and sometimes provide effective solutions to common issues.

# Check your cabling

This seems to be the largest cause for issues.

If the headset isn't detected, shows a black screen, does not see the motion controllers, try shuffling around your cables.

**9 issue out of 10 is resolved by fixing a connection issue (eg: try a different USB).**

# Making sure the Oasis driver is enabled

Following certain types of crashes, SteamVR may disable drivers in order to ensure "Safe Mode". Make sure that the "oasis" Add-on is turned On in SteamVR's Settings, under "Startup/Shutdown", and "Manage Add-Ons". If "Manage Add-Ons" is not visible, try enabling "Advanced Settings" in the bottom-left corner.

![image](https://github.com/user-attachments/assets/bc3347bd-7ec7-4f78-b77f-f9559047ea0c)
![image](https://github.com/user-attachments/assets/8e8ab899-db40-44f9-9944-416f928f8951)

# Clearing Environment Data

## 1st attempt

When first moving from the Mixed Reality Portal to Oasis Driver for Windows Mixed Reality, some data may be incorrect carried over. This may lead to a recurring crash shortly after opening SteamVR. To eliminate this issue, open SteamVR's Settings, then under "Windows Mixed Reality", set "Clear Environment Data" to "Clear on next start". Restart SteamVR to complete the operation. Complete SteamVR Room Setup. 

![image](https://github.com/user-attachments/assets/9cc758cd-ff4e-4eb1-bed8-27767dd41754)

## 2nd attempt

If that still doesn't solve the issue, you may have to manually delete some files.

Make sure SteamVR is shut down and follow **all 3 steps below**.

**Step 1**

Open a File Explorer window, then type `C:\ProgramData` in the navigation bar. Note that this folder is typically hidden by Windows, therefore you must type in the full name to enter it.

![image](https://github.com/user-attachments/assets/e1e14283-5222-4ecf-a224-0796e3d5b1e7)

Find the folder named `WindowsHolographicDevices` and delete it.

![image](https://github.com/user-attachments/assets/8b3e8eee-e8a1-4228-b6d7-9797cd5dc910)

**Step 2**

Open a File Explorer window, then type `%LocalAppData%` in the navigation bar. This folder is also named `C:\Users\<your user name>\AppData\Local`.

Find the folder named `WindowsHolographicDevices` and delete it.

![image](https://github.com/user-attachments/assets/ce841c26-55d8-4b3c-822a-4e1058632c85)

**Step 3**

You may now start SteamVR and perform the "Clear Environment Data" steps above once again. At this point now, all the previous data should really be gone.

# Revert All Settings in your GPU driver (eg: Nvidia Control Panel)

None of these settings are useful for VR and they almost always make things worse.

![image](https://github.com/user-attachments/assets/6e7485fc-9b37-4354-bc5c-b25b0adb4212)

# Making sure SteamVR is set as OpenXR runtime

Application using OpenXR require manual selection of the OpenXR runtime. In SteamVR's Settings, under "OpenXR", make sure that "Current OpenXR Runtime" is set to "SteamVR". Otherwise, click "Set SteamVR As OpenXR Runtime":

![image](https://github.com/user-attachments/assets/ebfc53b2-9537-4479-adca-82de568c1829)

![image](https://github.com/user-attachments/assets/88161f26-9105-4e0e-963a-c92494ef96dd)

# Disabling ALL other SteamVR Add-Ons

To remove any unnecessary variables from the troubleshooting process, turn of all SteamVR Add-Ons other than "oasis" in SteamVR's Settings, under "Startup/Shutdown", then "Manage Add-Ons". If "Manage Add-Ons" is not visible, try enabling "Advanced Settings" in the bottom-left corner.

![image](https://github.com/user-attachments/assets/2e4b2a42-3f9b-4ab3-99dc-df33910484ca)

# Disabling ALL OpenXR API Layers

To remove any unnecessary variables from the troubleshooting process, turn of all OpenXR API Layers in SteamVR's Settings, under "OpenXR", then "Manage OpenXR API Layers". If "Manage OpenXR API Layers" is not visible, try enabling "Advanced Settings" in the bottom-left corner.

# Restoring settings to Defaults

Reset all settings to default values in order to eliminate bogus settings. In SteamVR's Settings, under "Windows Mixed Reality", click "Reset Page To Default", then restart SteamVR.

![image](https://github.com/user-attachments/assets/cfcad464-a6b9-4267-bd9a-7568c1795164)

