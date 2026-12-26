# Porting notes

Some problems from this port that were interesting enough to write down. No code, only what was seen, what it turned out to be, and how we knew.

## How it works, in short

The Vita's program is ARM code. Instead of interpreting it while the game runs, every function was translated to C once, on a PC, and compiled for the
phone's processor. What the game asks of the console (files, threads, sound, graphics) is answered by a layer underneath. The Vita's shaders were
translated to SPIR-V the same way, so nothing has to be translated on the phone.

The game was made for 30 FPS and a 960 x 544 screen. Most of the work after the first picture went into those two numbers.

## The menu that breathed twice as fast

At 60 FPS, "PRESS THE START BUTTON" pulsed every half second instead of every second. The game's own clock was right. The interface animations, however,
always moved **two** steps a frame, because the makers knew a frame was 1/30 s. Looping animations now move one step at 60. Animations that play once,
such as a menu sliding in, were left at two: they are over sooner, and nobody missed the wait.

## Logos that jumped for a single frame

Now and then the title logo was drawn for one frame at the size and place of another sprite. The game keeps two sets of 2D vertices and writes into the older
one as soon as it has handed over a frame. That is safe on a Vita. Here a second thread records the drawing commands, and when it fell more than a frame
behind, it read vertices that already belonged to the next picture.

A first fix copied only one kind of draw and missed the logo. What found it was making the problem worse on purpose: with an artificial delay in the
recording thread, ten and more overwritten draws showed up on the title screen alone. With the fix, none.

## A hang that needed the same number twice

After some missions the screen stayed black while the music went on. Two worker threads slept and would never be woken.

ARM has a pair of instructions for changing a value safely: load it, then store only if nobody touched it in between. Our version compared values instead: if the number
was still the same, it stored. But the game's thread library reuses its queue entries, so a value can change **and change back**. The real processor notices,
a comparison does not. Giving every such word a version number cured it. The old code hung in 3 test runs of 3, the new one survived about
40,000 rounds.

## Two thousand shaders before the first picture

New effects used to stutter the first time they appeared, since the driver compiled them at that moment. Remembering what a phone had already seen helps only the
second time. So the combinations are now read from the game's files in advance: about 2,100 of them, built once after installing. On a moto g57 that
takes 8 seconds, and an expedition mission afterwards needed no new one.

## Copying the same trees 60 times a second

Each frame handed the GPU 6 to 10 MB of geometry. Measured, 97 to 99 % of it was the same as the frame before: houses do not move. It is now copied once
and kept. In a town that left 0.9 MB per frame. A test mode compared every byte at every use, 20 million times, and found none out of date.

## The driver that read past the end

PowerVR phones froze for almost exactly 40 seconds and then carried on. 40 seconds is not a number that appears anywhere in our code. Android's own drawing
thread was stuck in the driver at the same time, so it was the GPU that stood still.

The driver's own log gave the best hint so far: we mixed two kinds of depth settings within one pass, and it reacted by cutting the pass in two and
restoring the picture badly. That is gone since build 66. Whether it was the whole story, only someone with such a phone can tell.

## The cannon crash

Two phones, two versions, three crashes, always the same spot: the game closed while aiming a cannon. The log named an address that could not exist, `0xbc8188df`. Read as a fraction
instead of an address, it is -0.016.

The first person view has to know which Titan the player is locked on to, and looked it up at a fixed place inside the camera. The game has several kinds of
camera, and only one of them keeps a Titan there. The one for cannons keeps the speed of its stick in the same place. As long as the stick rested the value was
zero, which means "no Titan"; at the first movement it became an address made of nonsense. This bug was entirely ours.

## Things the original does not do

- **Mouths.** In the original, faces hardly move while people talk. Here the jaw follows the letters in the dialogue box: wide for an *a*, narrow for *i* and *u*, shut for *m*,
  *b*, *p*. It follows the text and not the voice, and only where there is a dialogue box.
- **First person.** The game's camera keeps running unseen. After its update the eye is moved to the character's head, and before the next one the game gets its
  own camera back, so nothing in the game knows. The hard part was somersaults: the view goes over with the body and always has to end up level.
- **Wide screens.** The game leaves out what its own narrower camera cannot see, so walls first ended in mid-air at both sides of the screen.
