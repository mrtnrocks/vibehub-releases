# vibehub-releases

Public distribution surface for **VibeHub**'s Direct download channel.

This repository holds **only** built artifacts — the cross-platform installers and
the [`electron-updater`](https://www.electron.build/auto-update) manifests that
power in-app self-updates for the Direct flavor. **No source code lives here.**

VibeHub's source is maintained privately. Releases are built and published here
automatically by GitHub Actions in the source repo. See
[ADR-0010](https://github.com/mrtnrocks/vibehub/blob/main/docs/adr/0010-direct-download-distribution.md)
for the distribution design.

## What's here

- Platform installers (Windows, macOS Intel + Apple Silicon, Linux AppImage)
- `electron-updater` update manifests (`latest*.yml`)

## Downloads

The latest installers are always available under
[Releases](https://github.com/mrtnrocks/vibehub-releases/releases/latest).