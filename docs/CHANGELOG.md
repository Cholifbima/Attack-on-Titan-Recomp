# Changelog

Build numbers are in brackets; the app shows them in the settings and in reports. Lines marked *unconfirmed* passed our tests on a PC but nobody has
confirmed them on the phones concerned.

## 1.0.0

**(80)** 2026-12-27
- SD card: the game is now found inside another folder of the card, and DLC packages are looked for in the card's Documents folder too.
- If the SD card with the game cannot be read, the game says so.
- Mods: blades, scabbards and ODM gear now have their names from the game, in the game's order.
- Gamepad: Select opens the Recomp settings. Hold Select to provoke Titans.
- New FOV button: hold and slide to set how wide you see, 0.5x to 3x. Turn it on in Recomp > Screen.
- Smooth edges now come in two kinds: FXAA with a percentage, and MSAA 2x or 4x, cleaner but heavier.
- Swiping in menus: one swipe moves one choice. In long lists, keep dragging up or down to go on.
- The app has a new name in the system. Saves and settings move over, then the game offers to remove the old version. Do not delete the Attack on Titan Recomp folder.
- The install screen says which file is missing: `work.bin`.
- Sound takes a little less of the processor, with the same result.
- *Unconfirmed on other phones.*

**(79)** 2026-12-26
- Fixed: a long line from Mikasa's scarf to a fixed place on the map, in the outfit without a jacket.
- Cloth, and a few effects, are calculated more exactly.
- *Settings > Screen > Check*: look for an update while the game is open. It is downloaded and installed from there.
- Bug reports are your choice now: the game asks once at the main menu. Off unless you say yes.
- While an update is being installed the game cannot be started, so it is not closed in the middle of play.
- The setting for HD textures is gone until there is a pack for it.
- *Unconfirmed on a phone.*

## 0.7

**(76)** 2026-12-26
- Less work for the processor again: Titans and allies, sound, preparing the picture. Graphics are unchanged. *Gain not measured.*
- The flash of the update check at the start is gone. *Unconfirmed on a phone.*

**(75)** 2026-12-26
- Less processor work in battle: the path search of Titans and allies looks at a few dozen places per step instead of about two thousand, with the
  same result. The sound is cheaper too. Graphics are unchanged. *Gain not measured on a phone yet.*
- The three story DLC are now in Indonesian as well.
- The app asks for the language, Indonesian or English, before the first installation. The installer itself is now in both languages.
- *Unconfirmed on a phone.*

**(74)** 2026-12-26
- Updates from inside the game: at the start the app asks this repository for a newer build, shows what is new, and downloads and installs it if you
  agree. The notes are shown once more after the update.
- Marker icons no longer flicker when the processor is busy.
- Sound: a better sample rate conversion (noise from high tones is about 40 dB lower), a limiter that does not distort, and more reserve against gaps.
- Phones with only two fast cores now keep the game's heavy threads on them. *Gain not measured yet.*
- The app says so when the 3D resolution is above what a Mali-G52 or similar chip can carry.
- A new mod guide in small steps, with buttons that copy the prompts for an AI.
- Saves can be loaded from a folder as well (PS Vita or Vita3K, decrypted).
- The game folder is called `Attack on Titan Recomp`. The old one is renamed at the first start, with everything in it.
- *Unconfirmed on a phone.*

**(73)** 2026-12-26
- Fixed: the game closed while aiming a cannon in first person.
- One press gets you off a cannon. It no longer has to be held.
- New step *Maximum* for the building detail distance.
- *Unconfirmed on a phone.*

**(72)** 2026-12-26
- Tapping a title or an empty row in a menu no longer sends the selection running through the list.
- Taps in the equipment and development screens reach the row you tapped.
- Swipe beside the list to turn the character.
- A warning when a custom driver known to be slow is used on a Mali-G52.

**(71)** 2026-12-26
- Gamepads: numbered buttons, unusual axes and unknown keys are understood, and a panel lets you set up each button.

**(70)** 2026-12-26
- Less work per pixel on Snapdragon. *Gain not measured yet.*

**(68, 69)** 2026-12-26
- The nape, arms and legs buttons are back as the default way to aim.

**(66, 67)** 2026-12-26
- PowerVR: a change for the black flicker and the freezes of up to 40 seconds. *Unconfirmed.*

**(63-65)** 2026-12-25
- Builds 50 to 62 were shipped with slow, measuring versions of the game code by mistake. Normal speed again.

## 0.6 (46-62)

- Three ways to aim at a Titan's nape, arms or legs.
- Mods: 3D models can be exported to Blender and imported again.
- DLC and mod screens.
- Lighter sharpening: 7 ms down to 1.2 ms per frame on an Adreno 710.
- First person: no more white flashes near the ground, and your own back is no longer in view when walking backwards.
- HUD stays sharp when the 3D resolution is below 100 %.

## 0.5 (38-45)

- First version for testers.
- First person view.
- Saves from a PS Vita.
- Custom GPU drivers.
- Choose who leaves when the squad is full.
- Runs on older processors (Cortex-A53, A73).
- Flat, wrong world colours on older Adreno drivers fixed.
- Touch delay cut from about 90 to 50 ms on the test PC.

## Before 0.5

Private builds. The first one that reached a battle ran at 30-44 FPS and could freeze after a mission.
