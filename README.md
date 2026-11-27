# Panorama Studio - downloads

Installers and automatic-update files for **Panorama Studio**, a desktop app that turns two phone
recordings of a football match (left half + right half) into one full-pitch video.

**Download:** open the [latest release](../../releases/latest) and pick:

| Computer | File |
|---|---|
| Windows 10 / 11 (64-bit) | `Panorama-Studio_<version>_windows-x64-setup.exe` |
| Mac with Apple Silicon (M1-M4) | `Panorama-Studio_<version>_macos-arm64.dmg` |
| Mac with Intel processor | `Panorama-Studio_<version>_macos-x86_64.dmg` |

The app is not code-signed yet. Windows: "More info" -> "Run anyway". Mac: right-click the app -> Open.

## Source code

Panorama Studio is free software under the **GNU AGPL-3.0**. The complete source code of every version is
attached to its release as `panorama-studio-<version>-source.zip`. It is built on
[reco](https://github.com/reco-project/video-stitcher) (AGPL-3.0).

The release named **`updater`** holds the files the app checks for updates. Please don't delete it.
