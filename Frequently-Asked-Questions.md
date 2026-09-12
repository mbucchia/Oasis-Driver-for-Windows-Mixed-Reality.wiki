### <u>Where can I get it?</u>

On the [Steam store page](https://store.steampowered.com/app/3824490/Oasis_Driver_for_Windows_Mixed_Reality/).

### <u>Is it free of charge?</u>

Yes.

### <u>Does it work with Windows 11 24H2 and above?</u>

Yes.

### <u>Does it work with Windows 10 or versions of Windows 11 older than 24H2?</u>

**This configuration is not supported**. You will not receive technical support for any version of Windows that isn't Windows 11 "Latest". Use at your own risk.

I cannot stop you from running this configuration, so here are some best practices when [[Using with older versions of Windows]], but again **do not bug the developer with support questions** for this configuration.

Do not leave negative reviews because you are unable to meet the minimum requirements - that is YOUR problem, not mine.

### <u>Does it work with Linux and derivatives?</u>

Yes.

All credit goes to [Bnuuy Solutions](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fbnuuy.solutions%2F) for developing the [Ignition](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fgithub.com%2FBnuuySolutions%2FIgnition) project to run SteamVR Windows drivers on Linux and to [Supremium](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fgithub.com%2FRealSupremium) for writing missing USB support in Wine as well as bring-up support for Oasis.

**Developer support is extremely limited** due to the large variations from one user to another. See [the instructions](https://store.steampowered.com/news/app/3824490/view/675130991105279383) for setting up Oasis on Linux. Join the [Linux VR Adventures](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fvronlinux.org%2Fdocs%2Fcommunity%2F) community for support.

### <u>Which headset can I use?</u>

It works with any Windows Mixed Reality headset, which are [listed here](https://learn.microsoft.com/en-us/windows/mixed-reality/enthusiast-guide/before-you-buy-faqs#technical-specifications).

### <u>Does it work with NVIDIA graphics cards?</u>

Yes.

### <u>Does it work with AMD graphics cards?</u>

Yes, but with some limitations.

With AMD Adrenalin 25.9.2 or 25.11.1 or newer, and when using exclusively Windows 11 24H2 & up, Oasis can be used with AMD GPUs.

- Some headsets do not work because of an [issue inside the AMD driver](https://steamcommunity.com/linkfilter/?u=https%3A%2F%2Fwww.reddit.com%2Fr%2FAmd%2Fcomments%2F1nk9qgo%2Fcomment%2Fnfb2o2j%2F). It's not possible to predict which headsets have issues.
- 60Hz mode is not available because the AMD driver does not advertise it.
- Note that some drivers bear the version number "25.10", which appear to be more recent than 25.9.2, however they are not. In case of doubt, use 25.11.1 or newer.

### <u>Does it work with Intel graphics cards?</u>

No.

### <u>Do I need to install anything else?</u>

No.

- Mixed Reality Portal **is not needed** and will not do anything.
- Windows Mixed Reality for SteamVR (Steam store) **is not needed** and will not do anything.
- OpenXR (and OpenXR Tools) for Windows Mixed Reality (Microsoft store) **is not needed** and will not do anything.
- Headset companion apps, such as the Mixed Reality Headset or HP Reverb G2 VR Headset Setup (Microsoft Store) **are not needed** and will not function.

### <u>What is supported?</u>

- Headset 6DoF tracking (this means both "looking around" aka 3DoF _and_ walking around aka the other 4,5,6DoF).
- Motion Controller 6DoF tracking.
- Motion Controller buttons & haptics. Touch controller emulation for compatibility.
- Motion Controller battery state.
- Rendering with Hidden Area Mesh (this is the black "mask" that hides pixels not visible due to optics, it helps with performance).
- Display at 90 Hz or 60 Hz.
- Running OpenVR and OpenXR applications.
- All SteamVR base features: overriding resolution, remapping controller buttons, motion smoothing, SteamVR overlay apps...
- Color gain/brightness settings.
- FOV Tangents (this option allows you to reduce FOV in order to gain performance).
- IPD slider (_Samsung Odyssey and HP Reverb G2 only_) (this is the physical slider that lets you adjust the position of the lenses).
- Eye Tracking (_HP Reverb G2 Omnicept only_).
- Basic monoscopic camera passthrough (Room view passthrough is also being worked on).

### <u>What is not supported (compared to the original Windows Mixed Reality product)?</u>

- No cliffhouse. Instead, use SteamVR Home.
- No Windows menu. Instead, use SteamVR dashboard.

### <u>Can it run applications outside of Steam?</u>

Yes.

Steam is just a storefront, and it is possible to run applications through SteamVR even if the application was not purchased on Steam, as long as the application uses OpenVR or OpenXR.

Some common examples:
- Microsoft Flight Simulator bought on Microsoft Store uses OpenXR;
- Digital Combat Simulator "Standalone" edition uses OpenVR or OpenXR;
- X-Plane 11 uses OpenVR and X-Plane 12 uses OpenXR...

Note that some of the early Microsoft Store applications do not use OpenVR nor OpenXR, but instead used the Windows Mixed Reality API. These applications will not be supported. There are only very few of them, and they were mostly demos/small free apps. None of them are AAA content.

### <u>Can I use it without motion controllers?</u>

Yes.

One trick that may not be obvious at first is closing the SteamVR dashboard without motion controllers! In order to do that, you have to right-click the SteamVR Status dialog, then press "Toggle dashboard":

![image](https://github.com/user-attachments/assets/67b08261-bbd9-4763-b8cf-888824265cf5)

### <u>The joysticks on my motion controllers are acting up, what should I do?</u>

Try increasing the joystick deadzone. Go to SteamVR Settings, "Controllers", then "Edit Thumbstick Settings".  Raise the value of "Thumbstick Deadzone" until the issue disappears.

![image](https://github.com/user-attachments/assets/e04547aa-4154-4800-b9a4-9cff742b4e7a)

### <u>I am having issues, what do I do?</u>

Follow the [[Troubleshooting Guide]].

### <u>Can I use "Open Space Calibrator" with it?</u>

Yes. I tested using Index Controllers. Note that Open Space Calibrator seems to crash occasionally. This doesn't seem related to Oasis, all the crashes I observed were inside Open Space Calibrator fragile hooks.

### <u>Can I use "OpenVR Motion Compensation" with it?</u>

No. There are two bugs in OVRMC that I reported [here](https://github.com/openvrmc/OpenVR-MotionCompensation/issues/31) and [here](https://github.com/openvrmc/OpenVR-MotionCompensation/issues/33). Once the OVRMC developers address these bugs, it will work.

### <u>Can I use "OpenComposite" with it?</u>

Yes and No.

You _can_ use OpenComposite, however the main selling point of it is to bypass SteamVR. Since Oasis is a SteamVR native driver, you will not be able to do that. SteamVR has to run. You _can_ still use OpenComposite to enable 3rd party OpenXR add-ons, but it is **HIGHLY NOT RECOMMENDED** and you will not receive technical support in that configuration.

### <u>Can I use "OpenXR Toolkit" with it?</u>

Yes and No.

OpenXR Toolkit is no longer officially in development, and it is **HIGHLY NOT RECOMMENDED** to use it. You will not receive technical support in that configuration.

### <u>Do I still need to use "OpenXR-Vk-D3D12"?</u>

No.

This tool was needed for certain applications, such as BeamNG.Drive, with the original OpenXR for Windows Mixed Reality, but is not needed when using Oasis Driver for Windows Mixed Reality.

### <u>Is it open source?</u>

No.

### <u>Can I make donations to support the developer?</u>

Donations are welcome and totally optional. You may use [GitHub sponsorship](https://github.com/sponsors/mbucchia) or [Ko-fi](https://ko-fi.com/mbucchia#) to make a donation. Thanks!

### <u>Tell me more about "Oasis"</u>

Oasis was the internal codename for Windows Mixed Reality within the Microsoft team.

Also, it is a brand of soft drinks that you can purchase in Europe and that I consistently enjoyed while growing up in France. It is truly fantastic, with my favorite flavor being the "Tropical" one. I miss it, now that I live outside of France.

![image](https://github.com/user-attachments/assets/bcaea347-ab80-454a-b3dd-a7aaa85b67c6)
