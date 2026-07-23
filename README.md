# EastWest & PACE iLok Fix Registry Patch (`fix_eastwest.reg`)

This directory contains `fix_eastwest.reg`, a comprehensive 462-section Windows Registry patch that resolves UI rendering bugs, kernel crashes, network initialization loops, and PACE service failures when running **EastWest Installation Center** and **iLok License Manager** in Wine / Cheapwine. Made with Gemini ! 🚀

---

## Quick Usage

To apply this registry patch to your Wine prefix:

```bash
cheapwine wine reg import fix_eastwest/fix_eastwest.reg
```

---

## Technical Deep-Dive: How Each Fix Works

### 1. User-Mode PACE Daemon Patch (`PaceLicenseDServices`)
* **The Problem:** In standard Windows installations, `PaceLicenseDServices` (`LDSvc.exe`) is registered with `"ObjectName"="LocalSystem"` and `INTERACTIVE_PROCESS` (`Type=0x110`), triggering Windows privilege elevation and kernel driver hooks.
* **How `fix_eastwest.reg` Fixes It:**
  ```reg
  [HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\PaceLicenseDServices]
  "ObjectName"=""
  "Type"=dword:00000010
  "Start"=dword:00000002
  ```
  - `"ObjectName"=""` strips the `LocalSystem` privilege escalation requirement, forcing Wine's service manager (`services.exe`) to execute `LDSvc.exe` as a standard user-space desktop process under the active user account (`heap`).
  - `"Type"=dword:00000010` (`WIN32_OWN_PROCESS`) changes the service from an interactive system service to a standard user-space process.

---

### 2. Disabling Kernel-Mode Drivers (`iLokDrvr` & `TPkd`)
* **The Problem:** Vanilla Wine (`wine-d2d1`) crashes with an unhandled page fault at `00000000` whenever Wine's `winedevice.exe` tries to execute Windows kernel-mode filter drivers (`iLokDrvr.sys` and `TPkd.sys`). This crash breaks Wine's internal RPC pipe, causing EastWest Installation Center to hang on *"Initializing..."*.
* **How `fix_eastwest.reg` Fixes It:**
  ```reg
  [HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\iLokDrvr]
  "Start"=dword:00000004

  [HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\TPkd]
  "Start"=dword:00000004
  ```
  - Setting `"Start"=dword:00000004` (Disabled) prevents Wine from loading kernel-mode `.sys` drivers, eliminating the page fault crash while letting user-mode `LDSvc.exe` handle license authentication cleanly.

---

### 3. SChannel, WinINet & Cryptography Network Keys (458 Sections)
* **The Problem:** EastWest Installation Center's C++ backend (`ewpaceapi.dll`) uses Windows WinINet and SChannel (SSL/TLS) to authenticate with `licensing.soundsonline.com` and `activation.paceap.com`. Vanilla Wine prefixes lack the registry structure for TLS 1.2/1.3 protocols, WinINet zone maps, and Windows Firewall COM stubs, resulting in the error: *"Details: License system could not be initialized. Session could not be opened:"*.
* **How `fix_eastwest.reg` Fixes It:**
  - **SChannel Protocols:** Registers TLS 1.0, 1.1, 1.2, and 1.3 client protocol keys under `HKLM\SYSTEM\CurrentControlSet\Control\SecurityProviders\Schannel\Protocols`.
  - **WinINet Zone Maps:** Registers Internet, Local Intranet, and Trusted Sites security zone maps under `HKLM\Software\Microsoft\Windows\CurrentVersion\Internet Settings`.
  - **Cryptography Providers:** Defines Microsoft Strong Cryptographic Provider trust roots and certificates under `HKLM\Software\Microsoft\Cryptography`.
  - **Windows Firewall Stubs:** Registers `HNetCfg.FwMgr` and `HNetCfg.FwAuthorizedApplication` COM class IDs under `HKLM\Software\Classes`, preventing socket blocking.

---

### 4. ClearType Font Anti-Aliasing & JavaFX Text Smoothing
* **The Problem:** EastWest Installation Center is built on **JavaFX 22**. JavaFX's subpixel LCD text anti-aliasing produces double-rendered, distorted, pixelated bold text in Wine.
* **How `fix_eastwest.reg` Fixes It:**
  ```reg
  [HKEY_CURRENT_USER\Control Panel\Desktop]
  "FontSmoothing"="2"
  "FontSmoothingType"=dword:00000002
  "FontSmoothingGamma"=dword:00000578
  "FontSmoothingOrientation"=dword:00000001
  ```
  - Enables ClearType font smoothing (`FontSmoothingType=2`), allowing JavaFX (when launched with `-Dprism.lcdtext=false`) to render clean, crisp typography.

---

## Summary Table of Registry Keys

| Registry Key Path | Value | Purpose |
| :--- | :--- | :--- |
| `HKLM\SYSTEM\CurrentControlSet\Services\PaceLicenseDServices` | `"ObjectName"=""`, `"Type"=0x10` | Runs PACE service as user-mode process |
| `HKLM\SYSTEM\CurrentControlSet\Services\iLokDrvr` | `"Start"=0x4` | Disables crashing kernel driver |
| `HKLM\SYSTEM\CurrentControlSet\Services\TPkd` | `"Start"=0x4` | Disables legacy kernel driver |
| `HKCU\Control Panel\Desktop` | `"FontSmoothing"="2"`, `"FontSmoothingType"=0x2` | Enables ClearType font smoothing |
| `HKLM\Software\Microsoft\Windows\CurrentVersion\Internet Settings` | *WinINet Zone Maps & TLS* | Fixes SSL handshake to licensing server |
| `HKLM\Software\Classes\HNetCfg.FwMgr` | *COM Stubs* | Prevents firewall socket blocks |
