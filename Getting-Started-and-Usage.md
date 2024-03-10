## 0. Set up your scambait VM
This document assumes that you have a virtual machine ready for scambaiting. Make sure you have a nice place for scambait fun tools somewhere in the VM and that you have a good way to invisibly run them. A tutorial for that is well out of the scope of this wiki and will not be covered.

This program requires the Microsoft Visual C++ redistributable libraries. Most systems have these already installed, but if you encounter issues running it, download them from the Microsoft website: ( [x86](https://aka.ms/vs/17/release/vc_redist.x86.exe) | [x64](https://aka.ms/vs/17/release/vc_redist.x64.exe) )

**Note**: it may be necessary to add an AV exclusion for your fun folder. Windows Defender's weird AI heuristics may flag the injector as potentially malicious. Evading AV detection is outside the scope of this project.

## 1. Download the latest release as well as windows-kill (optional, but highly recommended)
Binary releases can be found on [the releases page](https://github.com/RobotsOnDrugs/Moo.NoBlockInput/releases). The release version is smaller and faster, and can be launched by double-clicking without spawning a console window. This is the recommended version for most scenarios, but requires special handling for clean shutdown (see step 4 below). The debug version is recommended for troubleshooting without scammers around.\
`windows-kill` can be found [here](https://github.com/ElyDotDev/windows-kill). Place these in your special directory.

## 2. Configuration
The defaults are great to get you started, but you may want to change which processes to target or enable/disable the hooks at will. Since using the registry allows for toggling the state of the hooks, it is recommended to initialize the settings using the registry entry files included. See [here](https://github.com/RobotsOnDrugs/Moo.NoBlockInput/wiki/Configuration) for a full explanation of the configuration options.

## 3. Running the injector
**Important**: The injector *must* be run as administrator in order to inject into processes.\
The injector, once started, will run in the background and inject the special DLLs into target processes to hook calls to [BlockInput()](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-blockinput), preventing the application from being able to block user input, and [SendInput()](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput), blocking any input from the remote side.\
For 64-bit processes such as ScreenConnect Client, the 64-bit injector must be used, and for 32-bit processes such as Remote Utilities, the 32-bit injector must be used. Both injectors can be run at the same time without issues. It is recommended to run both as scheduled tasks with highest privileges.

## 4. Special handling for shutting down the injector
It is *not* recommended to forcibly terminate the injector. Doing so will result in the hook DLLs remaining in the target processes and running. At that point, there is no way to eject them and the processes would need to be restarted in order to be clean. If you don't want to restart the processes, you can disable the hooks via the registry as a workaround.\
The debug version of the injector will respond to Ctrl-C in the console and eject the DLLs, leaving the target processes in their original state. The release version, however, does not run in a console. It will still respond to Ctrl-C and eject DLLs cleanly, but must be sent the signal with `windows-kill`.
### 4.1. Usage of `windows-kill`
`windows-kill` has a 32-bit version and a 64-bit version. Use the version that matches the bitness of the injector you want to shut down. You will need to run from an elevated shell.\
Find the PID of the injector (`tasklist` is useful: e.g., `tasklist /FI "IMAGENAME eq noblock_input32.exe"`). Then invoke `windows-kill` as such: `windows-kill.exe -SIGINT <PID>`.