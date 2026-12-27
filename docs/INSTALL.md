# Install and first start

You need your own copy of the US version, **PCSE00812**. Other regions have a different program and will not start. (Saves are different: those
load from any region.)

## Steps

1. Install the APK.
2. Put your game file into the phone's `Download` folder. The app takes:
   - a `.zip` of the unpacked game, or
   - a `.pkg` together with `work.bin` (or the `.rif` file) from your own Vita.

   `.rar` and `.7z` do not work. Unpack them first.
3. Open the app, choose the language (you can change it later in the settings) and allow file access. It reads the game file and stores your progress.
4. Tap your file in the list. Leave the screen open while it unpacks. If it is interrupted, start it again.
5. When it is done you may delete the original file.
6. Press Play. The first start takes a little longer, because the shaders are prepared for your GPU. Later starts are quick.

Free space: about 3 GB for the unpacked game, on top of the file you copied over. The app says so if there is not enough.

## Bringing a save from a Vita

Settings > Screen > **Load a PS Vita save**. It takes a `.zip` of the save folder, or the file `app0000.dat`. The save you had is kept, and you can
switch back to it in the same place.

**Load a save folder**, in the row below it, takes the folder itself, from a Vita or from Vita3K. Two things to know:

- The save must be decrypted. On a Vita, open the save's folder with *Open decrypted* in VitaShell and copy it from there.
- Android does not let you pick a folder inside `Android/data`. If Vita3K keeps its saves there, copy the folder somewhere else first, for example to
  `Download`.

## DLC

Settings > DLC. Add your own DLC as `.zip` or `.pkg`; several at once is fine. It becomes active after the game is reopened.

## Updating

The app looks for updates by itself when it starts. Choose *Update* and it downloads and installs the new version, or *Later* to play first. Android
asks once for permission to install. You can also press *Settings > Screen > Check* while the game is open; the game closes for it, so save first.

By hand: install the new APK over the old one. Game data, saves, layouts and mods stay.

### From a test version

Test versions, and the 1.0.0 of 26 December, had another name in the system, so Android takes this one for a second app. Open the old one and choose
*Update*, then *Move*. It installs the new app, and button places, gamepad, language and GPU drivers go along. Allow file access once more. When your save
shows up, say yes to removing the old version.

If the old one has no *Update*, install the [update helper](https://github.com/Cholifbima/Attack-on-Titan-Recomp/releases/tag/update-helper) over it and open that.

Never delete the folder `Attack on Titan Recomp`: the game and your saves are in it.

The game lives in the folder `Attack on Titan Recomp` of your storage. Old test versions called it `AOT_PCSE00812`; it is renamed at the first start.
