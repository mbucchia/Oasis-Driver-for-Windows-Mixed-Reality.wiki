**Only follow these instructions when instructed to do so by the developer.**

# THE LOGS COLLECTED THROUGH THESE STEPS MAY CONTAIN PERSONAL INFORMATION, SUCH AS YOUR USER NAME OR YOUR COMPUTER NAME. BY PROCEEDING, YOU CONSENT TO SHARING THIS INFORMATION WITH THE DEVELOPER. YOU ARE SOLELY RESPONSIBLE FOR PROPER HANDLING OF YOUR OWN PERSONAL DATA AND THE DEVELOPER ASSUMES NO RESPONSIBILITY WHEN HANDLING YOUR PERSONAL DATA BEYOND THE USE OF "REASONABLE PRECAUTIONS".

# Creating a SteamVR Report

Click on the SteamVR Status window, then select "Create System Report".

![image](https://github.com/user-attachments/assets/a008605c-790c-40bc-8c61-e300b80f3fac)

In the dialog that appears, click "Save to File".

![image](https://github.com/user-attachments/assets/994fff25-573a-4a25-951a-c1f31195c793)

# Capturing Advanced Traces

Exit your application and/or SteamVR before beginning.

In the Steam Library, go to "Oasis Driver for Windows Mixed Reality", then right-click on the application name in the left pane and click "Manage" then "Browse local files". A Windows File Explorer will open. Navigate to the "Tracing" subfolder.

![image](https://github.com/user-attachments/assets/89f321b3-c4d9-436e-8bec-4c3e88c985dd)

In the subfolder, right-click on "Capture-ETL" and select "Run as Administrator".

![image](https://github.com/user-attachments/assets/c9564c21-0e96-45bc-b647-192b9cf30ef9)

Click Yes on the prompt asking permission to make changes to your device. A new window will open. **DO NOT CLOSE THIS WINDOW WITH THE X SIGN IN THE TOP RIGHT CORNER.**

![image](https://github.com/user-attachments/assets/70c84dad-501f-4868-a68e-999a1dfa983c)

With this window left opened, you may now reproduce your issue.

When done, go back to this window, and press any key to terminate collection of logs. **DO NOT CLOSE THIS WINDOW WITH THE X SIGN IN THE TOP RIGHT CORNER.**

A file named `DriverTracing.etl` was created in the "Tracing" subfolder.

# Saving a Core Dump

After a crash, head to `%LocalAppData\CrashDumps%` and grab the most recent `vrserver.exe.xxxxx.dmp` file. The file shall be compressed before being sent over to the developer.