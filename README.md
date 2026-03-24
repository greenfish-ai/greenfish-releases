# Greenfish Desktop Releases

This repository hosts release binaries for the [Greenfish](https://greenfish.is) desktop app. It exists so that `electron-updater` can access release assets from a public repo without requiring authentication.

**Source code** is maintained in a separate private repository.

## How it works

1. A version tag (`vX.Y.Z`) is pushed to the private source repo
2. GitHub Actions builds the Electron app for macOS and Windows
3. Release artifacts are published here automatically
4. The desktop app checks this repo for updates via `electron-updater`

## Release assets

Each release contains:

| File | Description |
|------|-------------|
| `Greenfish-X.Y.Z.zip` | macOS app (used by auto-updater) |
| `Greenfish-X.Y.Z.exe` | Windows NSIS installer |
| `latest-mac.yml` | macOS update metadata |
| `latest.yml` | Windows update metadata |

## Questions or issues?

Contact us at [greenfish.is](https://greenfish.is).
