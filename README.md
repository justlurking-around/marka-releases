# Marka releases

This repository contains release binaries and update metadata for **Marka**, a
local-first Windows assessment system for Philippine schools and review centers.

**The Marka source repository is private and is not published here.** This
repository contains no source code, build scripts, certificates, private keys,
databases, or learner records.

## Latest: 0.4.5

- Installer: `MarkaSetup-0.4.5.exe`
- Size: 80,850,688 bytes (about 80.9 MB)
- SHA-256: `0782ca0bd85d8f07f7667b84cca6f3442d2eb5bc34a80fa691191469d7e0d0f4`

0.4.5 adds the SHS Core and Academic/TechPro subject sets with units, Grade 2
and Grade 3 MATATAG subject sets, and a class-record subject picker that follows
the selected section. It keeps the 0.4.4 market-aligned pricing.

## Verify the download

```powershell
Get-FileHash .\MarkaSetup-0.4.5.exe -Algorithm SHA256
```

Compare the result with `SHA256SUMS.txt` and the hash in `manifest.json`. If the
hash does not match, do not run the installer.

## Installer signature

The installer is signed with the Marka private CA (`CN=Marka`). A Windows PC
that does not trust the current root may show an unknown-publisher or SmartScreen
warning. The SHA-256 is the integrity check. School IT can deploy the current
`MarkaRootCA.cer` to managed devices; request the public certificate and
deployment notes through the issue tracker at
https://github.com/justlurking-around/marka-releases/issues. The current root is
`CDEFFA7C22F2E62C63AE5F017E81E57B50709BF7`; 0.2.6 used a different root.

## License

Proprietary. See [LICENSE](LICENSE). No source code is provided. Use of the
software is governed by the Marka End User License Agreement supplied with the
installer. Redistribution of modified binaries is not permitted.
