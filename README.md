# Dark Triune by PtahWerks

Dark Triune reimagines Diablo I inside Diablo II: Resurrected. Start in Tristram and descend sixteen floors to Diablo. Version 0.1.0 runs on Windows x64. Setup requires internet access, and gameplay is offline.

## Download

Open the release’s **Assets** section and choose **Dark-Triune-Setup-0.1.0.exe**. The installer is unsigned. It contains the same Dark Triune mod package used in the successful second-PC playtest and uses a new setup wizard.

- Size **1,832,538,917 bytes**
- SHA-256 `15CD1CC7147C559BEBCA4C07F938E8067D5DB328EE37CB1B818BBE75D3268533`

## Install

1. Use your own licensed English Diablo installation with `Diablo.exe` and `DIABDAT.MPQ`, and Diablo II: Resurrected build **3.4.95032**. Allow at least **3 GiB** of free space for temporary files and **7 GiB** on the D2R drive, plus space for the installer download.
2. Launch unmodified Diablo II: Resurrected through Battle.net once, confirm Offline opens, and exit. Back up your saves before installing.
3. Run the setup EXE and confirm both game folders. After you approve installation and any required loader update, setup downloads and verifies the pinned FFmpeg archive and fetches D2RLoader when needed. An existing matching loader is reused. Setup backs up any loader files it replaces.
4. After setup succeeds, open **Dark Triune** inside the D2R game folder, run **Dark-Triune.exe**, and choose **Offline**.

Setup downloads about **235 MB** for FFmpeg and another **48 MB** if it needs to install or update D2RLoader. It uses the official upstream GitHub Releases and imports original assets from your local game installations.

The new wizard passed Windows installation tests for a fresh setup, reuse of D2RLoader 1.4.1-beta, and an approved upgrade from 1.3.1-beta. All three tests verified the installed mod files.

Dark Triune includes AI-generated voices for new dialogue, modeled on the original voices. Dark Triune is an independent fan project without endorsement from Blizzard or the original voice actors.

## Third-party components

The versions below are pinned for compatibility. Each component remains the work of its respective rights holders and carries its own terms and notices.

| Component | Version | How setup obtains it | Upstream |
| --- | --- | --- | --- |
| D2RLoader | 1.4.1-beta | Downloads the official ZIP when a matching loader is missing | [Official tagged release](https://github.com/D2RLoader/D2RLoader/releases/tag/v1.4.1-beta) |
| FFmpeg for Windows by Gyan Doshi | 8.0.1 full build | Downloads the official Windows ZIP during setup | [Windows build and source revision](https://github.com/GyanD/codexffmpeg/releases/tag/8.0.1) · [FFmpeg project](https://ffmpeg.org/) |
| StormLib | 9.26.0.3 | Included under the MIT License to read Diablo’s MPQ archive | [StormLib project](https://github.com/ladislav-zezula/StormLib) |
| CascLib | 1.50.0.206 | Included under the MIT License to read D2R’s CASC storage | [CascLib project](https://github.com/ladislav-zezula/CascLib) |

See the installed **Dark Triune/Licenses** folder for notices.
