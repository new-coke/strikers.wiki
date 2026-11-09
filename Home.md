You need a disc image made from your own copy of the game:

| Disc | ID |
|---|---|
| Super Mario Strikers (USA) | G4QE01 |
| Mario Smash Football (Europe) | G4QP01 |
| Super Mario Strikers (Japan) | G4QJ01 |

ISO/GCM (plain or NKit), CISO and GCZ work. Convert RVZ or WIA to ISO in Dolphin first: right-click the game, then Convert File Format...

## Setup

- [Windows](Windows)
- [macOS](macOS)
- [Linux](Linux)
- [Steam Deck](Steam-Deck)
- [Nintendo Switch](Nintendo-Switch)

## More

- [Controls](Controls)
- [Online](Online)
- [Texture packs](Texture-packs)
- [Troubleshooting](Troubleshooting)
- [Development](Development)

'language' in 'strikers.ini' sets the menu language on the European and Japanese discs: 'english', 'german', 'french', 'spanish', 'italian', or 'japanese' on the Japanese disc.

## Reporting a problem

Open an [issue](https://github.com/new-coke/strikers/issues) and attach 'strikers-log.txt' and any 'strikers-crash-log-<date>.txt'. If you've relaunched since, attach 'strikers-log-previous.txt' instead. Say which release you're on, your disc's region, your operating system, and your graphics card and its driver version.

To write one, open the settings app, go to Game > Advanced, set 'log' to 1 (press Add if it isn't listed) and press Save. Then play until the problem happens. The logs go beside 'strikers.ini': the game's folder, or '~/.config/strikers' for the AppImage. On the Switch, set 'log = 1' in 'switch/strikers/strikers.ini'.

If the game gets stuck on a screen, also set 'log_scenes' to 1.
