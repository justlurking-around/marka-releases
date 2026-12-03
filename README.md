# Marka releases

This repository contains release binaries and update metadata for **Marka**, a
local-first Windows assessment system for Philippine schools and review centers.

**The Marka source repository is private and is not published here.** This
repository contains no source code, build scripts, certificates, private keys,
databases, or learner records.

## Latest: 0.4.4

- Installer: `MarkaSetup-0.4.4.exe`
- Size: 80,842,824 bytes (about 80.8 MB)
- SHA-256: `540a8ef1bb668ccf47f61036cddfb16d44647f5fa1631963e6b69761366a741a`

0.4.4 introduces fairer, market-aligned pricing: Adviser $3.49, Department $6.99,
School $11.99, and Unlimited $22.99 per month, with yearly billing at ten months'
price. It also adds the SHS track/strand to sections and the SF9, and publishes
the pricing on the website.

## Verify the download

```powershell
Get-FileHash .\MarkaSetup-0.4.4.exe -Algorithm SHA256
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
