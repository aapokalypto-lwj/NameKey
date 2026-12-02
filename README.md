# NameKey

NameKey is a Windows browser that opens Web3 names (such as .usa, .india and .eth names) directly, with no extension and no DNS change.

## Download

Get **NameKey-Setup.exe** from the [latest release](../../releases/latest).

SHA-256 of the installer (v7z5):

```
d2e14f7029009c84332847b16dfb0b713f5199d2d284115d44e074f39dadf35a
```

Check it on Windows before you run it: `certutil -hashfile NameKey-Setup.exe SHA256`

## Verify it yourself

The installer is not code-signed yet, so Windows SmartScreen will show a warning. Do not take our word for it: check the file yourself.

First, compute the SHA-256 of the file you downloaded. In PowerShell:

```
Get-FileHash .\NameKey-Setup.exe -Algorithm SHA256
```

Or in Command Prompt: `certutil -hashfile NameKey-Setup.exe SHA256`

Second, the result must be exactly the hash shown above. If it differs, do not run the file.

Third, look the same hash up on VirusTotal (the report is public): https://www.virustotal.com/gui/file/d2e14f7029009c84332847b16dfb0b713f5199d2d284115d44e074f39dadf35a

Scan result on 2 December 2026: 4 of 49 engines that returned a verdict flag the file (generic or heuristic names: Trapmine, Jiangmin, Gridinsoft, VBA32), the others report nothing. Heuristic hits like this are common for new, unsigned installers. Read the report, judge for yourself, and scan the file again any time.

## Guides

- [Browser guide (EN)](namekey-browser-guide-en.pdf) / [Guía del navegador (ES)](namekey-guia-navegador-es.pdf)
- [Site permissions (EN)](namekey-site-permissions-en.pdf) / [Permisos de sitios (ES)](namekey-permisos-sitios-es.pdf)
- [Example names to try](example-names.md)

Status: beta. Windows only for now.
