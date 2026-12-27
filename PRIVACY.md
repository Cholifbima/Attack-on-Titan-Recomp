# Privacy

The app uses the internet for two things: looking for a newer version, and bug reports.

**Updates.** At each start, and when you press *Check* in the settings, the app reads one small file from
[GitHub](https://github.com/Cholifbima/Attack-on-Titan-Recomp/blob/main/update.json). If you choose to update, the
APK is downloaded from GitHub. GitHub sees your IP address, as any website does. Nothing about you or your phone is sent.

**Bug reports are off by default.** The game asks once, at the main menu, and nothing is sent unless you say yes.
You can change it any time in *Settings > Screen > Bug report*. While they are on, a report is sent when
you press *Send*, and also by itself after a crash, a freeze, or when Android closed the game for lack of memory.

(Up to version 0.7 they were on by default.)

A report contains:

- what you wrote, and a picture of the game taken when you pressed the button
- the game's own log and Android's log lines of this app, and how the game last closed
- the phone's model, Android version, chip, graphics driver, memory, screen and battery saver state
- the game's settings
- frame rate, temperature and memory use of the last minutes

No account, contacts, location, phone number or advertising ID. The server does not store your IP address. It keeps a keyed hash of it for about an hour
to limit abuse. Reports are read by the developer to fix the game.

**File access** is asked for so that the game's folder stays visible to you and your game file can be found.
