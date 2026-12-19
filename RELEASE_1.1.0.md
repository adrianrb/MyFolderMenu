# MyFolderMenu 1.1.0

[![English](https://img.shields.io/badge/lang-English-blue.svg)](RELEASE_1.1.0.md)
[![Português](https://img.shields.io/badge/lang-Português-green.svg)](RELEASE_1.1.0.pt.md)

Native C++/Win32 release focused on a clearer tray mouse-button split.

## What's New

- **Left-click the tray icon** now opens the configured **folder list** directly.
- **Folders and files are activated with the left mouse button only** inside that menu.
- **Right-click the tray icon** opens the remaining management menu (`Pastas`, `Configurações...`, `Sobre`, `Sair`), which keeps right-button activation.
- The folder-list menu no longer responds to right-button activation, while management commands still do.

## Downloads

- `MyFolderMenu-1.1.0-win64.zip` — executable, README, version file, release notes.
- `SHA256SUMS.txt` — SHA-256 checksum.

## Installation

1. Download `MyFolderMenu-1.1.0-win64.zip`.
2. Extract to any folder.
3. Run `MyFolderMenu.exe`. The app starts in the tray.

No runtime installation required: the executable uses static CRT.

## Requirements

- Windows 10 or 11, x64.
- No additional dependencies.

## Download Verification

```powershell
Get-FileHash .\MyFolderMenu-1.1.0-win64.zip -Algorithm SHA256
```

Compare with the hash in `SHA256SUMS.txt` attached to the release.

## Notes

- Version displayed in **About** is read from the executable's `VERSIONINFO`.
- Configuration and logs are not sent anywhere; everything stays local.
- Based on the behavior of the original C# WinForms MyFolderMenu.
