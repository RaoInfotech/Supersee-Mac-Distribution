# SuperSee for macOS

This repository publishes SuperSee macOS installers and auto-update packages for the **production** agent.

It is separate from the Windows distribution repo (`RaoInfotech/Supersee-Distribution`). Do not upload Windows `.exe` files here, and do not upload Mac packages to the Windows repo.

The production Mac agent checks this URL:

```text
https://api.github.com/repos/RaoInfotech/Supersee-Mac-Distribution/releases/latest
```

## Install

1. Open the latest [Releases](https://github.com/RaoInfotech/Supersee-Mac-Distribution/releases) page.
2. Download `SuperSee-<version>.dmg`.
3. Open the disk image and drag **SuperSee** into **Applications**.
4. Launch SuperSee from Applications and grant Screen Recording, Accessibility, and Camera when macOS asks.

Ad-hoc or unsigned builds are for internal testing only. Customer builds must be Developer ID signed, notarized, and stapled.

## Release assets

Each production release uses tag `<version>` (example: `5.1.15`) and release name `v<version>`. Do not mark the release as a prerelease, or `/releases/latest` will skip it.

Upload:

| Asset | Purpose |
|---|---|
| `SuperSee-<version>.dmg` | First install. App plus Applications shortcut. |
| `SuperSee-<version>.zip` | Signed `SuperSee.app` for the in-app updater. |
| `SHA256SUMS.txt` | SHA-256 hashes of the DMG and zip. |

Current Mac builds are Apple silicon (`arm64`). If an Intel or universal package is added later, keep the filename scheme stable.

## System requirements

- macOS 13 or later
- Apple silicon
- Internet access to the SuperSee admin panel

## Support

Contact your system administrator or SuperSee support at [https://supersee.raoinfo.tech/support](https://supersee.raoinfo.tech/support).
