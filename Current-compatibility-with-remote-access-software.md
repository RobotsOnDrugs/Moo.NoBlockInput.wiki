# Compatibility
|Software name|Status|Bitness|Notes|
|:---|:---|:---|:---|
|Alpemix|:large_blue_circle:|32|Input is still blocked with the privacy screen, but remote input is blocked.|
|AweSun|:heavy_check_mark:|64||
|AnyDesk|:heavy_check_mark:|32||
|Chrome Remote Desktop|:grey_question:|:grey_question:|Requires Google accounts on both sides and is rarely used by scammers.|
|ConnectWise ScreenConnect|:heavy_check_mark:|64||
|QuickAssist|:x:|64|Unlikely to be supported any time soon if at all. It uses Edge webview processes which are spawned with extra protection and cannot be hooked. See below for a workaround.|
|Remote Utilities|:heavy_check_mark:|32|The privacy screen does not block input, it does make it impossible to see what you're doing.|
|SupRemo|:heavy_check_mark:|32|May be unable to eject the hook in edge cases. Fix available in upcoming 0.7.1.|
|TeamViewer|:large_blue_circle:|64|Input is still blocked with the privacy screen, but remote input is blocked.|
|UltraViewer|:heavy_check_mark:|32|Fix available in upcoming 0.7.1.|
|More to be filled in...||||

### Quick Assist workaround
Powershell commands:
```powershell
# May need to be run as administrator
# Uninstall Quick Assist (requires a reboot)
Remove-WindowsCapability -online -name App.Support.QuickAssist~~~~0.0.1.0
# Uninstall the Microsoft Store completely if you want to make it much more difficult for a scammer to reinstall Quick Assist
Get-AppxPackage -alluser *WindowsStore* | Remove-Appxpackage
```
