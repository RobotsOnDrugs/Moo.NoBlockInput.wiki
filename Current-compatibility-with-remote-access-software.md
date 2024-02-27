# Compatibility
|Software name|Status|Bitness|Notes|
|:---|:---|:---|:---|
|Alpemix|:grey_question:|32 :grey_question:|The black screen seems to still block input, but other programs can use SendInput().|
|AweSun|:heavy_check_mark:|64||
|AnyDesk|:heavy_check_mark:|32||
|Chrome Remote Desktop|:grey_question:|:grey_question:|Requires Google accounts on both sides and is rarely used by scammers.|
|ConnectWise ScreenConnect|:heavy_check_mark:|64||
|QuickAssist|:x:|64|See below|
|Remote Utilities|:grey_question:|:grey_question:|Blocking input should work; blocking sending input hasn't been tested yet.|
|SupRemo|:heavy_check_mark:|32 :grey_question:|May be unable to eject the hook in edge cases. Fix available in upcoming 0.7.1.|
|TeamViewer|:grey_question:|64 :grey_question:||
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
