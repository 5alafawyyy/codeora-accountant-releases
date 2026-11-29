# CODEORA Accountant — Releases

This repository holds **release downloads only** for CODEORA Accountant, the Windows accounting and point-of-sale
program by [CODEORA](https://codeora.dev). It does not contain source code.

Product site: <https://accountant.codeora.dev>

## Download

Open **[Releases](../../releases/latest)** and download one of these:

| File | What it is |
|---|---|
| `CODEORA-Accountant-<version>-Light-Kit.zip` | Client kit: .NET 10 runtimes + CODEORA Accountant setup. If SQL Server Express is not installed, the kit downloads it from Microsoft's official link and checks the Microsoft signature first (internet needed, about 250 MB). |
| `CODEORA-Accountant-<version>-Setup.exe` | The program setup alone, for PCs that already have .NET 10 and SQL Server. |
| `*.sha256` | SHA-256 checksum of each file. |

A **Full kit** that also includes SQL Server 2022 Express (for offline installs) is available from CODEORA on request.

## Check the download

In PowerShell, compare the result with the matching `.sha256` file:

```powershell
Get-FileHash .\CODEORA-Accountant-26.1.4.112-Light-Kit.zip -Algorithm SHA256
```

## Install

1. Extract the kit ZIP to a folder.
2. Double-click `Install-CODEORA.cmd` and click **Yes** when Windows asks for administrator rights.
3. Follow the steps in `ابدأ-هنا.txt` (Arabic) or `Docs\INSTALLATION-AND-UPGRADE-GUIDE.md`.

Requirements: Windows 10/11 64-bit. Activation of a licence needs TPM 2.0 and UEFI boot; without a licence the program
runs as the Limited version (50 entries).

The setup is not code-signed yet, so Windows SmartScreen may warn. Run it only if you downloaded it from this page or
from CODEORA directly, and the SHA-256 matches.

## Third-party components

The kit includes Microsoft .NET runtime installers, redistributed unchanged. SQL Server Express is downloaded from
Microsoft. Their licence terms belong to Microsoft and are shown during setup.

## Support

<https://accountant.codeora.dev> — © CODEORA
