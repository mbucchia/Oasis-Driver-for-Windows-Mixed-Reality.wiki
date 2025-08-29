# Reverting headset unlock

Download the [Custom Resolution Utility (CRU)](https://www.monitortests.com/forum/Thread-Custom-Resolution-Utility-CRU) and run the `reset-all.exe` program included in the utility.

# Reverting motion controllers unlock

Unpair (remove) the motion controller in the Bluetooth settings in Windows, then pair it again.

# Clearing environment data

Open a File Explorer window, then type `C:\ProgramData` in the navigation bar. Note that this folder is typically hidden by Windows, therefore you must type in the full name to enter it.

![image](https://github.com/user-attachments/assets/487ec758-6579-42f4-86f9-98023c7a3895)

Find the folder named `WindowsHolographicDevices` and delete it.

![image](https://github.com/user-attachments/assets/2ef19a9f-79b7-4618-9e4a-7dc546c191db)

# SteamVR

Uninstall the "Oasis Driver for Windows Mixed Reality". There are no global settings left after that.

# Device Manager

If you disabled the Mixed Reality device manually, remember to re-enable it (same as below but click "Enable device" instead):

![image](https://github.com/user-attachments/assets/5447b401-d0ea-4ca7-8996-a6e2e7dbc536)
