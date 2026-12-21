<div align="center">
  <img src="https://github.com/user-attachments/assets/6d982e96-1e7a-44ee-bd8d-98a8ab8e2824" alt="T6 Requiem" width="720" />
  <h1>T6 Requiem — Android</h1>
  <p>Native ARM64 port of <strong>Call of Duty: Black Ops II</strong> for Android, Native Vulkan and also DXVK are available.</p>
</div>

# T6Requiem 2.5

## New Features

- Added Barracks.
- Added profile progression system.
- Added a new Workshop interface for browsing and managing mods.
- Added GSR support for Adreno GPUs.
- Added separate Multiplayer profiles for Host Match/Matchmaking and Host Match with Unlock All.
- Added OpenGL ES API (experimental).
- Added error log export functionality.

## Fixes

- Fixed black screens when using Medium and High Depth of Field settings.
- Fixed Vulkan rendering issues involving multi-mip textures.
- Fixed Vulkan out-of-device-memory errors.
- Fixed several rendering and pipeline synchronization issues.
- Fixed various crash issues.
- Fixed an issue where keyboard and mouse settings were not being saved.
- Fixed the WRITE_FAILED error when launching the game.

## Improvements

- Improved Vulkan rendering and resource synchronization.
- Improved GPU compatibility, including fixes for PowerVR depth-format filtering limitations.
- Improved pipeline compilation priority to reduce missing weapon and hand rendering.
- Improved GPU memory management and recovery from allocation failures.
- Improved Android storage handling with atomic writes and Storage Access Framework fallback.

**Requirements:** An Arm64 device with Vulkan 1.0 or OpenGL ES 3.2 support is required.

## Nintendo Switch

Be sure to also check out the BO2 Requiem version for [Nintendo Switch](https://github.com/HDErick/BO2-Requiem-NX/releases/latest).

# Current Crossplay Network #
- [Android](https://github.com/SoldadoGhost/T6Requiem-APK)
- [Nintendo Wii U](https://github.com/tonytrawl/bo2-unbound)
- [Nintendo Switch](https://github.com/HDErick/BO2-Requiem-NX)
- [Nintendo Switch 2](https://github.com/HDErick/BO2-Requiem-NX)
- SOON: Xbox One/Series
- SOON: PC Client
- SOON: Linux handhelds (R36S , R36H)
- SOON: PsVITA

## Features

- Zombies and Multiplayer
- Crossplay with Nintendo Wii U through Project Unbound and Nintendo Switch
- PC crossplay starting with Beta 3
- Touch controls and physical controller support
- Native `arm64-v8a` execution — no x86 emulation

## Requirements

**Recommended minimum**

- Snapdragon 765
- Adreno 620 GPU
- 6 GB RAM
- Android device with Vulkan support and a 64-bit ARM processor

> You must own the original Steam version of Call of Duty: Black Ops II, including the Zombies and Multiplayer game files. The APK does not replace the original game files.

## Download and Install

1. Download the latest stable APK from **Releases**.
2. Install the APK and open the launcher.
3. Follow the launcher's instructions to set up or update the required game files.
4. Select **Zombies** or **Multiplayer** and start the game.

## Bugs and Feedback

Bugs may occur. Please report them in the T6 Requiem Discord server. Include the following details when possible:

- Device model
- Android version
- What happened and how to reproduce it
- `BO2/t6requiem_log.txt`, if available

## Credits

- Requiem / Black Ops II decompilation project and its contributors
- Project Unbound / https://discord.gg/yUz2YqxnU
- Project Requiem / https://discord.gg/FGAJkchE38

## Disclaimer

T6 Requiem is an unofficial community project and is not affiliated with or endorsed by Activision or Treyarch. Call of Duty: Black Ops II and its original assets belong to their respective rights holders. Do not redistribute proprietary game files without authorization. 
