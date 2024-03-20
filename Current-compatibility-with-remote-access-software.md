# Compatibility
Note: comment in [issue #9](https://github.com/RobotsOnDrugs/Moo.NoBlockInput/issues/9) if there is a specific program you would like to have tested or if you encounter issues with a specific program.
|Software name|Status|Bitness|Process name to block|Notes|
|:---|:---:|:---:|:---|:---|
|AeroAdmin|:heavy_check_mark:|32|AeroAdmin.exe|Blocking keyboard/mouse input is not supported. Blocking SendInput is known to work.|
|Alpemix|:large_blue_circle:|32|Alpemix.exe|Input is still blocked with the privacy screen, but remote input can be blocked. However, the part of the screen that is shared can be limited, resulting in much annoyance for the scammer.|
|AmmyyAdmin|:grey_question:|:grey_question:|:grey_question:||
|AnyplaceControl|:grey_question:|:grey_question:|:grey_question:||
|AnyViewer|:heavy_check_mark:|32|AVCore.exe|Blocking keyboard/mouse input is only available in the pro version and is not tested, but blocking it should work. Blocking SendInput is known to work.|
|AweSun|:heavy_check_mark:|64|AweSun.exe||
|AnyDesk|:heavy_check_mark:|32|AnyDesk.exe||
|Chrome Remote Desktop|:grey_question:|:grey_question:|:grey_question:|Requires Google accounts on both sides and is rarely used by scammers.|
|ConnectWise ScreenConnect|:heavy_check_mark:|64|ScreenConnect.WindowsClient.exe||
|CrossLoop|:grey_question:|:grey_question:|:grey_question:||
|DeskRoll|:grey_question:|:grey_question:|:grey_question:||
|DesktopNow|:grey_question:|:grey_question:|:grey_question:||
|Devolutions|:grey_question:|:grey_question:|:grey_question:||
|Distant Desktop|:grey_question:|:grey_question:|:grey_question:||
|DWService|:grey_question:|:grey_question:|:grey_question:||
|FixMe.IT|:grey_question:|:grey_question:|:grey_question:||
|Getscreen.me|:grey_question:|:grey_question:|:grey_question:||
|GoToAssist|:grey_question:|:grey_question:|:grey_question:||
|GoToMeeting|:grey_question:|:grey_question:|:grey_question:||
|GoToMyPC|:grey_question:|:grey_question:|:grey_question:||
|HopToDesk|:grey_question:|:grey_question:|:grey_question:||
|IperiusRemote|:heavy_check_mark:|32, 64|IperiusRemote.exe|Iperius cannot block input or blank the screen.|
|ISLOnline|:grey_question:|:grey_question:|:grey_question:||
|JumpDesktop|:grey_question:|:grey_question:|:grey_question:||
|LiteManager|:grey_question:|:grey_question:|:grey_question:||
|LogMeIn123|:grey_question:|:grey_question:|:grey_question:||
|QuickAssist|:x:|64|msedgewebview2.exe|Unlikely to be supported any time soon if at all. It uses Edge webview processes which are spawned with extra protection and cannot be hooked. See below for a workaround.|
|Radmin|:grey_question:|:grey_question:|:grey_question:||
|RemotePC|:grey_question:|:grey_question:|:grey_question:||
|RemoteRipple|:grey_question:|:grey_question:|:grey_question:||
|Remote Utilities|:heavy_check_mark:|32|rfusclient.exe|While the privacy screen does not block input, it does make it impossible to see what you're doing.|
|RustDesk|:grey_question:|:grey_question:|:grey_question:||
|ShowMyPC|:grey_question:|:grey_question:|:grey_question:||
|SolarWindsDameware|:grey_question:|:grey_question:|:grey_question:||
|Splashtop|:grey_question:|:grey_question:|:grey_question:||
|SupRemo|:heavy_check_mark:|32|Supremo.exe|May be unable to eject the hook in edge cases. File a bug report with any relevant information if you encounter this.|
|TeamViewer|:large_blue_circle:|32, 64|TeamViewer_Desktop.exe|Input is still blocked with the privacy screen, but remote input can be blocked.|
|Thinfinity|:grey_question:|:grey_question:|:grey_question:||
|TightVNC|:grey_question:|:grey_question:|:grey_question:||
|UltraViewer|:heavy_check_mark:|32|UltraViewer_Desktop.exe||
|Zoho|:grey_question:|:grey_question:|:grey_question:||

### Quick Assist workaround
Powershell commands:
```powershell
# May need to be run as administrator
# Uninstall Quick Assist (requires a reboot)
Remove-WindowsCapability -online -name App.Support.QuickAssist~~~~0.0.1.0
# Uninstall the Microsoft Store completely if you want to make it much more difficult for a scammer to reinstall Quick Assist
Get-AppxPackage -alluser *WindowsStore* | Remove-Appxpackage
```
