# Troubleshooting

### "This is not the right game file"
Only PCSE00812, the US version, works. If it is the right one, the copy is damaged or incomplete: copy it to the phone again.

### It closes right after "compiling shaders"
Update first: versions before 0.5 build 40 used instructions that older processors do not have. If a current version still does it, open an
issue with your phone model.

### Crash when using a cannon
Known, fixed in build 73. It happened while the view was set to first person. On an older build, switch to third person before you enter a
cannon.

### I cannot get off the cannon
Before build 73 you have to **hold** the Action button until the character climbs down.

### Colours are wrong, the ground is white, the world flickers
1. If you installed a custom driver, go back to the phone's own.
2. Settings > Graphics > *Picture repair* > way 1. If that does not help, way 2. The game reopens after each.
3. Report it with a picture. This is nearly always a matter of one GPU driver version, so the model matters.

### Slow
See [Settings](SETTINGS.md): 3D resolution first, then shadows, then the 30 FPS limit. A phone that gets hot slows down after ten minutes or so,
whatever the settings; 30 FPS helps there more than anything else. Go back to the phone's own driver before you compare.

### The controller is not recognised
Open the gamepad panel and press its buttons one by one. If nothing arrives there at all, the controller is probably in touch mode (some brands call it
"game" or "V3" mode): it then pretends to be a finger, and no game can see its buttons. Switch it to standard gamepad mode.

### DLC does not show
The game looks for DLC only while starting. Close it completely and open it again.

### The scarf or a cloak hangs down to the ground
Seen once, after changing the outfit of Mikasa. We could not make it happen again. If it happens to you, report it and name the outfit.
