# Marka releases

This repository contains release binaries and update metadata for **Marka**, a
local-first Windows assessment system for Philippine schools and review centers.

**The Marka source repository is private and is not published here.** This
repository contains no source code, build scripts, certificates, private keys,
databases, or learner records.

## Latest: 0.4.8

- Installer: `MarkaSetup-0.4.8.exe`
- Size: 80,886,544 bytes (about 80.9 MB)
- SHA-256: `bd675cf7251a77d10bd2319739c53f2a118b5fc2a0b7b0c1d4064d6ad543f63f`

0.4.8 adds the Kindergarten and Grade 1 competency checklist. Kindergarten uses the
four official developmental domains and 60 competencies; Grade 1 uses the PACE
competencies for Reading and Literacy, Language, Mathematics, GMRC, and Makabansa.
A-E ratings are saved per learner and term, the PACE form and descriptive progress
report print on A4 portrait, and these two levels route away from numeric grades.

## Verify the download

```powershell
Get-FileHash .\MarkaSetup-0.4.8.exe -Algorithm SHA256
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
