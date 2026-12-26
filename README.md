# Attack on Titan Recomp

*[Baca dalam bahasa Indonesia](README.id.md)*

The PS Vita game *Attack on Titan* (2016, US version, PCSE00812) running natively on Android.

This is not an emulator. The game's ARM code was translated ahead of time to C and compiled for 64-bit Android, its graphics calls go to
Vulkan, and the controls were rebuilt for a touch screen. It runs at 60 FPS on phones where the original was locked to 30.

**Status:** 0.7, in testing. The story can be played, but expect bugs. See the [changelog](docs/CHANGELOG.md).

**This repository holds documentation only.** The port is closed source, and there is no public download here yet.

## What it does

- **60 FPS** with the game running at its normal speed, or a 30 FPS mode for weak phones.
- **Full screen.** Phones are wider than the Vita. You see more to the left and right, nothing is stretched.
- **Touch controls made for this game.** No virtual D-pad: you tap menus directly, drag to turn the camera, and the action button shows what
  it will do (mount, resupply, rescue). Every button and every part of the battle HUD can be moved and resized.
- **First person view**, which the original does not have.
- **Resolution from 40 % to 200 %**, FSR upscaling, smoother edges, far buildings in full detail, colour filters.
- **Mods**: swap textures and 3D models of characters and Titans from inside the app, with a preview.
- **Your Vita save**: load it from a zip, any region.
- **Indonesian and English** text.
- Gamepads, custom GPU drivers for Adreno, and optional cheats.

## What you need

| | |
|---|---|
| Android | 10 or newer, 64-bit (arm64-v8a) |
| GPU | Vulkan. See [compatibility](docs/COMPATIBILITY.md) for measured phones |
| Storage | about 3 GB, plus room for the game file while it is unpacked |
| The game | your own copy of PCSE00812. **Nothing of the game is included, and requests for it will be closed** |

## Documentation

- [Install and first start](docs/INSTALL.md)
- [Controls](docs/CONTROLS.md)
- [Settings, and what to lower first](docs/SETTINGS.md)
- [Compatibility and measured frame rates](docs/COMPATIBILITY.md)
- [Troubleshooting](docs/TROUBLESHOOTING.md)
- [Making mods](docs/MODS.md)
- [Porting notes](docs/PORTING-NOTES.md): the more interesting bugs and how they were found
- [Changelog](docs/CHANGELOG.md)

## Reporting a bug

Use the beetle button in the game: it sends the log along with your description, which is worth far more than a description alone. If the game
does not start at all, open an issue here with your phone model, the app version and what you see.

## Credits

Port by Yanpei.

The Vita3K and VitaSDK projects documented much of how the console works.

*Attack on Titan* belongs to its owners: Hajime Isayama, Kodansha, Koei Tecmo and others. PlayStation is a trademark of Sony. This is an
unofficial fan project, not connected to any of them.

The text in this repository is © its author, all rights reserved.
