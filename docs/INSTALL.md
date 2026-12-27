# Install and first start

You need your own copy of the US version, **PCSE00812**. Other regions have a different program and will not start. (Saves are different: those
load from any region.)

## Steps

1. Install the APK.
2. Put your game file into the phone's `Download` folder. The app takes:
   - a `.zip` of the unpacked game, or
   - a `.pkg` together with `work.bin` (or the `.rif` file) from your own Vita.

   `.rar` and `.7z` do not work. Unpack them first.
3. Open the app, choose the language (from build 75 on; you can change it later in the settings) and allow file access. It reads the game file and stores your progress.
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

From build 74 on the app looks for updates by itself when it starts. Choose *Update* and it downloads and installs the new build, or *Later* to play
first. Android asks once for permission to install.
From 1.0 on you can also press *Settings > Screen > Check* while the game is open; the game closes for it, so save first.

**The app has a new name in the system** (`com.aot.vitport`) since 27 December 2026. Android takes it for a second app, so it moves over once:

1. Open the version you have and choose *Update*. The old app then offers to move. Choose *Move*; it installs the new app and opens it.
2. Allow file access once more. Button places, gamepad, language and GPU drivers are taken over.
3. Android asks to remove the old version. Say yes when your save shows up. Never delete the folder `Attack on Titan Recomp`: the game and your saves are in it.

Builds before 74 cannot update themselves. Install `AOT-Recomp-1.0.0-pindah.apk` from the release over the old one, open it, and go on from step 1 at *Move*.

By hand: installing `AOT-Recomp-1.0.0.apk` beside the old version works too. The save and mods are used as they are, but without the step above the buttons have to
be placed again.

The game lives in the folder `Attack on Titan Recomp` of your storage. Builds before 74 called it `AOT_PCSE00812`; it is renamed at the first start,
nothing is copied again.
