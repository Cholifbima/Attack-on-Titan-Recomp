# Compatibility

These numbers come from bug reports sent by testers between versions 0.5 and 0.7, not from a benchmark. Each is the median frame rate over the last
minutes of **battle** before the report. Scenes, settings and room temperature all differ, so read them as "about this", not as a ranking. People
also report more often when something is wrong.

## Runs well at 60

| GPU | Chip | Phones seen | 3D resolution | FPS in battle |
|---|---|---|---|---|
| Adreno 735 | Snapdragon 8s Gen 3 | Xiaomi 24069PC21G | 100 % | 60 |
| Adreno 710 | Snapdragon 7s Gen 2, SM6435 | Xiaomi 23116PN5BC, moto g57 power | 100 % | 60 |
| Adreno 618 | Snapdragon 732G | Xiaomi M2007J20CG | not recorded | 60 |
| Mali-G615 MC2 | Dimensity 7300 | Infinix X6876 | 100 % | 60 |
| Mali-G615 MC2 | Dimensity 7300 | Infinix X6876 | 200 % | 48-50 |
| Mali-G76 | Helio G90T class | Xiaomi M2101K7BNY | 125 % | 60 |
| Mali-G57 MC2 | Helio G99 | Infinix X6850, X6853, X6882 | 85-100 % | 52-60 |

## Playable, better with lower settings

| GPU | Chip | Phones seen | 3D resolution | FPS in battle |
|---|---|---|---|---|
| Adreno 610 | Snapdragon 680 | OPPO CPH2565, Xiaomi 2201117TY, 220333QAG | 60-75 % | 33-47 |
| Mali-G52 MC2 | Helio G80/G85 class | vivo V2109, OPPO CPH2577 | 60-75 % | 44-45 |
| Mali-G57 | Unisoc T606 class | Infinix X6725C | 75 % | 44 |
| Mali-G72 MP3 | Helio P60 | OPPO CPH1823 | 60 % | 47 |

With the 30 FPS limit on, the Mali-G52 and Adreno 610 phones in our reports held 29-30, even at 100 % and above.

## Weak: use the 30 FPS limit and 40-50 %

| GPU | Chip | Phones seen | FPS in battle |
|---|---|---|---|
| PowerVR | Unisoc T603 | itel A665L | 24-30 |
| PowerVR | Unisoc SC9863 | itel A6611L | 23-29 |
| PowerVR | Helio G35 / P35 class | OPPO CPH2269, CPH2325 | 20-29 |

PowerVR phones also had freezes lasting up to 40 seconds and black flicker. Version 0.7 changes what we believe causes both. Nobody with such a phone
has confirmed it yet.

## Known not to start or not to work

- 32-bit phones, and Android 9 or older.
- Regions other than PCSE00812.

## Your phone is missing?

Send a report from the game while a battle is running. The frame rates come along by themselves.
