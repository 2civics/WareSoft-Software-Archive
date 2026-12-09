# WareSoft Software Archive (2003–2015)

An official archive of the original **Authenticode-signed installers** for classic Windows utilities and games developed by **WareSoft Software** between 2003 and 2015.

> **Archival Notice:** The original source code for these titles is no longer available. Every installer linked below is an unmodified original binary carrying the WareSoft Software digital signature. You can verify authenticity by checking **Properties > Digital Signatures** on any `.exe` and comparing its checksum against the SHA-256 digest listed on the [Releases](https://github.com/2civics/WareSoft-Software-Archive/releases/tag/v1.0-archive) page.

## Included Titles

| Title | Version | Target OS | Description | Installer |
| :--- | :--- | :--- | :--- | :--- |
| **98/ME Smoker** | 1.2 | Windows 98 / Me | Performance tweaking utility built to optimize Windows 98 and Windows Me responsiveness and settings. | [98smoker.exe](https://github.com/2civics/WareSoft-Software-Archive/releases/download/v1.0-archive/98smoker.exe) |
| **XP Smoker Pro** | 6.1 | Windows XP | All-in-one Windows XP performance, service, and registry tuning suite with automated presets and granular system tweaks. | [xpspro.exe](https://github.com/2civics/WareSoft-Software-Archive/releases/download/v1.0-archive/xpspro.exe) |
| **Vista Smoker Pro** | 2.7 | Windows Vista | System optimization and registry tweaking utility for Windows Vista service management, performance tuning, and security settings. | [vistapro.exe](https://github.com/2civics/WareSoft-Software-Archive/releases/download/v1.0-archive/vistapro.exe) |
| **7Smoker Pro** | 2.0 | Windows 7 | Windows 7 performance and security tweaker featuring a One-Button Autotuner, service presets, and over 100 security settings. | [7smokerpro.exe](https://github.com/2civics/WareSoft-Software-Archive/releases/download/v1.0-archive/7smokerpro.exe) |
| **8Smoker Pro** | 1.0 | Windows 8 | Windows 8 registry and system settings optimization utility for tuning OS performance and background services. | [8smokerpro.exe](https://github.com/2civics/WareSoft-Software-Archive/releases/download/v1.0-archive/8smokerpro.exe) |
| **RefreshPC** | 2.0 | Windows XP – 8 | Safe system reset utility that restores Windows services and key registry entries to default settings, clears temp folders, and reverts unwanted tweaks. | [refreshpcinstall.exe](https://github.com/2civics/WareSoft-Software-Archive/releases/download/v1.0-archive/refreshpcinstall.exe) |
| **XP TCP/IP Repair** | 2.2 | Windows XP – 8 | GUI network troubleshooting utility that resets corrupted TCP/IP stacks and Winsock/LSP entries to restore internet connectivity. | [xptcprep.exe](https://github.com/2civics/WareSoft-Software-Archive/releases/download/v1.0-archive/xptcprep.exe) |
| **Registry Smoker** | 1.7 | Windows | Registry scanner and cleaner designed to locate and remove invalid or orphaned entries from the Windows Registry. | [regsm.exe](https://github.com/2civics/WareSoft-Software-Archive/releases/download/v1.0-archive/regsm.exe) |
| **Bad Shortcut Killer** | 2.0 | Windows XP – 10 | Start Menu and Desktop cleanup utility that scans for and removes broken or dead shortcuts. | [bshkill.exe](https://github.com/2civics/WareSoft-Software-Archive/releases/download/v1.0-archive/bshkill.exe) |
| **WareSoft Sudoku** | 1.0 | Windows | Classic desktop Sudoku puzzle game featuring over a million 9x9 puzzles and solve-time tracking. | [sudoku_setup.exe](https://github.com/2civics/WareSoft-Software-Archive/releases/download/v1.0-archive/sudoku_setup.exe) |

## TV & Press Archive

* **TechTV — *Call for Help* (2003):** Leo Laporte and Roger Chang featured **XP Smoker** as the *Free File of the Day*, walking through its Windows XP registry, L2 cache, and Internet Explorer tweaks on air. [Watch the segment cued to 4:20](https://www.youtube.com/embed/sJZBk-yO87M?start=260)

## Antivirus False-Positive Note (\Superfast Shutdown)

Previous releases included superfast.exe (**Superfast Shutdown**), a legacy utility that invokes the native Windows NT kernel API (**NtShutdownSystem** in **ntdll.dll**) directly to bypass standard application shutdown timeouts. Because this low-level behavior frequently triggers heuristic antivirus detections, the executable was removed from this repository to avoid false-positive reports and potential issues with GitHub hosting, distribution, and security scanning.

Historical versions may still contain the executable; if using an archived release, verify the SHA-256 hash against a trusted source before running, and only use these legacy system utilities on supported Windows versions or within virtual machines.

## Download the Archive

### Using Git (Recommended)
```powershell
git clone [https://github.com/2civics/WareSoft-Software-Archive.git](https://github.com/2civics/WareSoft-Software-Archive.git)
cd WareSoft-Software-Archive
```

### Quick Download via PowerShell (No Git Required)
```powershell
Invoke-WebRequest -Uri "[https://github.com/2civics/WareSoft-Software-Archive/archive/refs/heads/main.zip](https://github.com/2civics/WareSoft-Software-Archive/archive/refs/heads/main.zip)" -OutFile "WareSoft-Software-Archive.zip"
Expand-Archive -Path "WareSoft-Software-Archive.zip" -DestinationPath "." -Force
Remove-Item "WareSoft-Software-Archive.zip"
```

### Using GitHub CLI
```powershell
gh repo clone 2civics/WareSoft-Software-Archive
```

## License & Attribution

Original freeware/archived binaries © Danny Wareham (WareSoft Software). Preserved for historical and archival reference.
