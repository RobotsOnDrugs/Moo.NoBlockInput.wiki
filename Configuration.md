# Configuration
Configuration is handled in one of two places - the registry or a TOML file. Currently, the registry has precedence, but if there is no configuration in the registry, the TOML file is used. Registry entry files and a TOML file with the defaults are provided.\
The TOML file cannot used to configure the state of the hooks, and will be non-configurable and set to enabled. The default list of processes is not hardcoded, and the injector will not run if there is no usable configuration from either source. If there is no registry configuration and `log_directory` is specified in the TOML configuration, log files will be kept for the injector only.\
*Note*: TOML configuration may be deprecated in the future.

The hook state options will take effect immediately while the DLL is injected. Changes to the other options will not take effect until the injector is restarted.\
***Very important***: if input is already blocked, it cannot be unblocked. However, once the responsible program releases the block, it can be prevented from blocking input again. Terminating the responsible process or pressing Ctrl-Alt-Del are ways to release the block if needed.

## Locations
- `HKEY_LOCAL_MACHINE\SOFTWARE\Moo\NoBlockInput` (64-bit injector/DLL)
- `HKEY_LOCAL_MACHINE\SOFTWARE\WOW6432Node\Moo\NoBlockInput` (32-bit injector/DLL)
- `injector.toml` in the same directory as the injector
## Options
| Configuration option | Registry value name/type | TOML value name/type | Default | Note |
| :--- | :--- | :--- | :--- | :--- |
| Enable the `BlockInput` hook | `BlockInputHookEnabled` / `REG_DWORD` | N/A | `1` | `0` to disable the hook; all other values to enable it |
| Enable the `SendInput` hook | `SendInputHookEnabled` / `REG_DWORD` | N/A | `1` | `0` to disable the hook; all other values to enable it |
| Names of the processes to inject into | `Processes` / `REG_MULTI_SZ` | `processes` / `Array` | (see below) | |
| Name of the ETW trace | `TraceName` / `REG_SZ` | `trace_name` / `String` | (see note) | If empty, defaults to `NoBlockInput` for x64 and `NoBlockInput_x86` for x86. It is not recommended to change this unless you have some very special need and my be removed in the future |
| Name of the hook DLL | `HookDllName` / `REG_SZ` | `hook_dll_name` / `String` | (see note) | If empty, defaults to the base name of the injector with the `.dll` extension instead of `.exe`. It is not recommended to change this unless you have some very special need and my be removed in the future |
| The path of the log directory | `LogDirectory` / `REG_SZ` | `log_directory` | N/A | Must be a valid *absolute* path. Hooked processes are not able to know the path of the injector and putting logs in a Program Files subirectory would be messy. |

### Current default processes
- x64: `ScreenConnect.WindowsClient.exe`
- x86: `rfusclient.exe`, `Supremo.exe`, `AnyDesk.exe`