This is a custom FPT Windows x64 package, and `Application/` is the working copy of it with modified restriction behaviour. It documents a finding, it is not a supported product.

## Repository layout

Two folders, everything else is metadata.

| Path | What it holds |
| --- | --- |
| `Application/` | The runnable program: `SafeExamBrowser.exe`, `SafeExamBrowser.Client.exe`, SEB and CefSharp assemblies, Chromium resources, plus the `Configuration`, `Reset` and `Service` component folders |
| `Installation/` | `SEB_3.10.0.794_AutoSettings.msi`, the Windows Installer package for the same build, 311 MB |
| `.gitattributes` | Declares that `.dll`, `.exe` and `.msi` are stored with Git LFS |
| `README.md` | This file |

## Versions

| | Version | Source |
| --- | --- | --- |
| Build in this repository | 3.10.0.794 | Custom FPT package |
| Replacement build | 3.12 | Custom FPT package, dated 15 November 2026 |

The 3.10.0.794 and 3.12 versions are custom packages, not official releases (upstream's latest is 3.10.2). The MSI is what matters: it installs the build to `C:\Program Files (x86)\`, registers the service and creates Start Menu shortcuts, while the `Application` folder is just a working copy.

## Installation

This build requires version 3.10.0.794. The 3.12 package replaces it and removes the behaviour being studied.

1. Check the installed version under Settings → Apps → Safe Exam Browser.
2. If 3.12 is installed, uninstall it completely first, as its service component conflicts with the older build.
3. Install `Installation/SEB_3.10.0.794_AutoSettings.msi`.
4. Verify that the registered version is 3.10.0.794 before starting a session.

The package creates two uninstall entries: Safe Exam Browser (x64) and Safe Exam Browser, both showing version 3.10.0.794.

## Launch

Open `Application/` and double click `SafeExamBrowser.exe`. That starts the modified build from the folder, no installation needed.

- Keep the folder intact, as the executable depends on the DLLs and Chromium resources inside it.
- If a session leaves the machine in a blocked state, run `Application/Reset/SafeExamBrowser.ResetUtility.exe`.

## What the patch actually changes (technical breakdown)

This section documents the exact modifications found in the `3.10.0.794` binaries, established by decompiling the bundled assemblies and comparing them with upstream SEB source at tag `v3.10.0` (`SafeExamBrowser/seb-win-refactoring`). Every SEB assembly in `Application/` reports version `3.10.0.794` / `3.10.0 BETA (x64)`.

### Quick summary

| File | Class / method | Behaviour after patch |
| --- | --- | --- |
| `Application/SafeExamBrowser.Monitoring.dll` | `KeyboardInterceptor` | No keyboard hook is installed; callback always returns `false` and logs `Key allowed: ...` |
| `Application/SafeExamBrowser.Monitoring.dll` | `MouseInterceptor` | No mouse hook is installed; the old callback is never reached |
| `Application/SafeExamBrowser.Monitoring.dll` | `Clipboard` | Policy is forced to `Allow`; clipboard is never cleared and no timer runs |
| `Application/SafeExamBrowser.Monitoring.dll` | `RemoteSessionDetector` | `IsRemoteSession()` always returns `false` |
| `Application/SafeExamBrowser.Monitoring.dll` | `ApplicationMonitor` | Blacklist/whitelist and window checks are bypassed; `IsAllowed()` always returns `true` |
| `Application/SafeExamBrowser.exe` (Runtime) | `KioskModeOperation` | Kiosk mode / custom desktop is completely disabled |
| `Application/SafeExamBrowser.Browser.dll` | `ResourceHandler.AppendCustomHeaders` | Two fixed SEB hashes are sent instead of per-request computed ones |
| `Application/SafeExamBrowser.UserInterface.Shared.dll` | `WindowExtensions.ExcludeFromCapture` | Always returns `true` without calling `SetWindowDisplayAffinity` |

### 1. `SafeExamBrowser.Monitoring.dll` — input, clipboard, remote-session and application monitoring removed

- **Keyboard (`Keyboard/KeyboardInterceptor.cs`)**
  - `Start()` is empty: it no longer calls `nativeMethods.RegisterKeyboardHook(KeyboardHookCallback)`.
  - `Stop()` is empty: it no longer calls `DeregisterKeyboardHook`.
  - `KeyboardHookCallback(...)` no longer checks `settings.AllowEsc`, `AllowAltF4`, `AllowSystemKey`, `AllowPrintScreen`, `AllowCtrlC/V/X`, `AllowF1`–`F12`, the `Injected` modifier, etc. It only logs `Key allowed: {key} (code: {keyCode}) with modifier: {modifier}` and returns `false` (do not block).
  - `Log(...)` is empty.
  - Result: every key combination, including Alt+Tab, Alt+F4, Win, PrintScreen and Ctrl+C, reaches the operating system unfiltered.
- **Mouse (`Mouse/MouseInterceptor.cs`)**
  - `Start()` is empty (no `RegisterMouseHook`); `Stop()` only performs a no-op read (no `DeregisterMouseHook`).
  - The `MouseHookCallback` logic is still present in the binary but is never registered, so the middle, right and auxiliary buttons are no longer blocked.
- **Clipboard (`Clipboard.cs`)**
  - `Initialize(ClipboardPolicy policy)` ignores its argument, sets `this.policy = ClipboardPolicy.Allow`, never calls `EmptyClipboard()` and never starts `timer`.
  - New log strings make the intent explicit: `Clipboard is configured to be ALWAYS ALLOWED, not starting monitoring.` and `Initialized clipboard with FORCED policy 'Allow'.`
  - `Terminate()` no longer clears the clipboard; `Timer_Elapsed()` is empty.
- **Remote session (`RemoteSessionDetector.cs`)**
  - `IsRemoteSession()` was replaced with `return false;` — `SystemInformation.TerminalServerSession` is no longer read and the debug log is gone. As a result, the `DisableRemoteConnections && detector.IsRemoteSession()` condition in `RemoteSessionOperation` (Runtime) can never be true.
- **Application monitor (`Applications/ApplicationMonitor.cs`)**
  - `IsAllowed(IProcess)` and `IsAllowed(Window)` were both replaced with `return true;`.
  - `SystemEvent_WindowChanged(IntPtr handle)` is empty: no more `TryHide(window)` / `Close(window)` for windows outside the whitelist.
  - `HandleExplorerStart(IProcess)` is empty: the `ExplorerStarted` event is no longer raised.
  - `Timer_Elapsed(...)` still tracks process starts/stops for logging, but the calls to `HandleExplorerStart`, `IsAllowed`, `TryTerminate`, `AddFailed` and `AddForTermination` were removed. In short, the blacklist is no longer enforced.
  - Note: `VirtualMachineDetector.IsVirtualMachine()` was **not** modified; the `VirtualMachinePolicy` rule still behaves as upstream.

### 2. `SafeExamBrowser.exe` — kiosk mode disabled

In `Runtime/Operations/Session/KioskModeOperation.cs`:

- `Perform()`, `Repeat()` and `Revert()` only log and return `OperationResult.Success`; the `switch` on `Security.KioskMode` was removed.
- `CreateCustomDesktop()` is empty: no `desktopFactory.CreateRandom()`, no `customDesktop.Activate()`, no `processFactory.StartupDesktop = customDesktop` and no `desktopMonitor.Start(...)`.
- Result: even if the configuration requests `CreateNewDesktop` or `DisableExplorerShell`, kiosk mode is never applied (`CloseCustomDesktop()` still contains its original code, but there is normally no custom desktop to close).

### 3. `SafeExamBrowser.Browser.dll` — fixed Config Key / Browser Exam Key hashes

In `Handlers/ResourceHandler.cs`, `AppendCustomHeaders(...)` no longer calls:

```csharp
keyGenerator.CalculateConfigurationKeyHash(settings.ConfigurationKey, request.Url)
keyGenerator.CalculateBrowserExamKeyHash(settings.ConfigurationKey, settings.BrowserExamKeySalt, request.Url)
```

Instead it writes two hard-coded values:

```csharp
headers["X-SafeExamBrowser-ConfigKeyHash"] = "7abf43906498a72886c79028b621b6c4a5bfe62674a868b6797b1a80dd018480";
headers["X-SafeExamBrowser-RequestHash"]    = "b27ca37681935d36eda62d2984fdcfdb71c87b8d96c2307d8c8369beac8ec165";
```

`KeyGenerator` in `SafeExamBrowser.Configuration.dll` is intact; only the call site was replaced. Every request to the same host therefore carries the same fixed pair of SEB headers, independent of the actual configuration key, salt and URL.

### 4. `SafeExamBrowser.UserInterface.Shared.dll` — windows no longer excluded from screen capture

In `Utilities/WindowExtensions.cs`, `ExcludeFromCapture(this Window window)` was replaced with `return true;` — it no longer calls `SetWindowDisplayAffinity(handle, WDA_EXCLUDEFROMCAPTURE)`. SEB windows are thus not hidden from screenshots or screen sharing by the OS.

### 5. What is NOT patched

To avoid overclaiming: the URL filter (`RequestFilter`, `RegexRule`, `SimplifiedRule`), `DownloadHandler.CanDownload`, `IntegrityModule` (code-signature and session-cache verification), `KeyGenerator`, `VirtualMachineDetector`, proctoring instruction handling and the `Application/Service/` component all retain upstream logic. `Application/SEB Bypass.lnk` is only a shortcut to `D:\SafeExamBrowser\Application\SafeExamBrowser.exe`, not a patch mechanism.

> This section only records binary findings for research and verification; see the NOTICE below for usage restrictions.

## Does it leave traces? (forensic notes)

Yes. The patch does not suppress SEB's own logging or installation footprint, and it adds a few distinctive indicators of its own.

### On a machine where the build runs

- **SEB log files** are still written to `%LOCALAPPDATA%\SafeExamBrowser\Logs\` with the standard timestamped names: `<timestamp>_Runtime.log`, `<timestamp>_Client.log`, `<timestamp>_Browser.log` and `<timestamp>_Service.log`. The reset utility writes `<timestamp>_ResetUtility.log` to the same folder.
- The Runtime log header still records `Version 3.10.0 BETA (x64), Build 3.10.0.794`, the computer name, model/manufacturer and a fresh `Runtime-ID` on every start. That build string alone differs from the stable upstream 3.10.0 build (826).
- **Patch-specific log lines in the Client log** are the clearest indicator:
  - `Key allowed: <key> (code: <code>) with modifier: <modifier>` — this line does not exist in upstream SEB; upstream logs `Blocked '<modifiers><key>' (...) when <state>.`
  - `Clipboard is configured to be ALWAYS ALLOWED, not starting monitoring.`
  - `Initialized clipboard with FORCED policy 'Allow'.`
  - `Clipboard monitoring was not active (ALWAYS ALLOWED).` / `Finalized clipboard (ALWAYS ALLOWED).`
- **Missing log entries** are just as telling: no `Registered system capture start event` / `Registered system foreground event`, no `Started clipboard monitoring`, no `Successfully activated custom desktop`, no `Blocked ... mouse button` and no `belongs to blacklisted application` messages even when the configuration enables those restrictions.
- Standard SEB files are still created: `%LOCALAPPDATA%\SafeExamBrowser\Cache\`, `%LOCALAPPDATA%\SafeExamBrowser\Temp\cache.bin`, `%APPDATA%\SafeExamBrowser\SebClientSettings.seb` and `%ProgramData%\SafeExamBrowser\SebClientSettings.seb`.
- **Network side:** the two fixed headers `X-SafeExamBrowser-ConfigKeyHash` and `X-SafeExamBrowser-RequestHash` are sent on every matching request. Because their values never change with URL or session, they are trivially distinguishable in server, proxy or packet-capture logs from genuine per-request SEB hashes.
- **Installation side:** the MSI footprint is unchanged — files under `C:\Program Files (x86)\`, the registered Windows service, Start Menu shortcuts, and the two uninstall entries named Safe Exam Browser (x64) and Safe Exam Browser, both reporting 3.10.0.794.

### In this repository

- Both shortcuts (`SEB Bypass.lnk` and `SafeExamBrowser (2).lnk`) carry Windows Shell Link metadata from the original authoring machine: target `D:\SafeExamBrowser\Application\SafeExamBrowser.exe`, volume label `DU LIEU`, TrackerDataBlock machine ID `laptop-370cge7a`, and creation/modification FILETIMEs around 2025-06-01.
- Every SEB assembly carries `3.10.0.794` / `3.10.0 BETA (x64)` instead of a released build number, and the shipped PDBs retain original source paths such as `/src/files/.\safeexambrowser.*.cs`.
- The two hard-coded hash strings above are plain UTF-16/ASCII literals inside `SafeExamBrowser.Browser.dll`, so scanning the binary for `7abf4390...` or `b27ca376...` identifies the patched build directly.

This section is an inventory of indicators for research and detection, not guidance on concealing them.

## Cleanup / restoring a clean state

Use this after you are finished testing to return the machine to a normal, supported SEB installation. It removes only the **local** artifacts described above. It cannot remove records held by an exam server, proxy or institution, and it is not a way to conceal unauthorized activity.

### 1. Remove the patched build

1. Close any running `SafeExamBrowser.exe`, `SafeExamBrowser.Client.exe` and `SafeExamBrowser.BrowserSubprocess.exe` processes.
2. If you installed the MSI, uninstall **both** entries from Settings → Apps: `Safe Exam Browser (x64)` and `Safe Exam Browser` (both report 3.10.0.794). The uninstaller should also remove the service and Start Menu shortcuts.
3. If you only ran the portable copy, delete the cloned `Application/` folder. That also removes `SEB Bypass.lnk` and `SafeExamBrowser (2).lnk`.
4. The Windows service is named `SafeExamBrowser` (display name `Safe Exam Browser Service`, account `LocalSystem`, start type `Automatic`). If it survived the uninstall, run these in an **elevated** Command Prompt:

```cmd
sc.exe stop SafeExamBrowser
sc.exe delete SafeExamBrowser
```

### 2. Remove local SEB data and logs

Run in an elevated PowerShell session. These directories are used by SEB generally, so check them first and delete only what you intend to remove:

```powershell
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\SafeExamBrowser"
Remove-Item -Force "$env:APPDATA\SafeExamBrowser\SebClientSettings.seb" -ErrorAction SilentlyContinue
Remove-Item -Force "$env:ProgramData\SafeExamBrowser\SebClientSettings.seb" -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force "C:\Program Files\SafeExamBrowser" -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force "C:\Program Files (x86)\SafeExamBrowser" -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force "$env:APPDATA\Microsoft\Windows\Start Menu\Programs\SafeExamBrowser" -ErrorAction SilentlyContinue
Remove-Item -Recurse -Force "$env:ProgramData\Microsoft\Windows\Start Menu\Programs\SafeExamBrowser" -ErrorAction SilentlyContinue
```

Verify before and after with:

```powershell
Get-Service SafeExamBrowser -ErrorAction SilentlyContinue
Get-ChildItem "$env:LOCALAPPDATA\SafeExamBrowser" -ErrorAction SilentlyContinue
```

### 3. Restore a supported build

Install a supported package — for example the FPT 3.12 replacement, or an official release from `SafeExamBrowser/seb-win-refactoring` — then confirm in Settings → Apps that the reported version is no longer 3.10.0.794 and that the `SafeExamBrowser` service is running only if that build requires it.

### 4. Verify the cleanup

- `sc.exe query SafeExamBrowser` should report that the service does not exist (unless reinstalled by the supported build).
- No `*_Runtime.log`, `*_Client.log`, `*_Browser.log` or `*_Service.log` files should remain under `%LOCALAPPDATA%\SafeExamBrowser\Logs\`.
- No `cache.bin` should remain under `%LOCALAPPDATA%\SafeExamBrowser\Temp\`.
- The installed `SafeExamBrowser.exe` / `SafeExamBrowser.Client.exe` should report the version of the build you intentionally installed, not `3.10.0 BETA (x64), Build 3.10.0.794`.

# NOTICE

**Educational & Experimental Use Only**

This software is an unofficial custom build of Safe Exam Browser (SEB), modified exclusively for educational, research, and experimental purposes.

- Do not use this software for cheating, academic dishonesty, or unauthorized examination activities.
- Do not use it to circumvent institutional policies, security controls, or examination regulations.
- Use this software responsibly and only in environments where you have appropriate authorization.
- This build is not affiliated with, endorsed by, or officially supported by the original SEB development team.
- The software is provided "AS IS", without any warranties or guarantees.
- Users are solely responsible for their use of this software and must comply with applicable laws, licenses, and institutional policies.

**This custom build is intended for learning and experimentation, not for facilitating academic misconduct.**
