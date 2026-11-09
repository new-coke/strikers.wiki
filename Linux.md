Builds for x86-64 and arm64 need glibc 2.35 or newer: Ubuntu 22.04, Debian 12, Fedora 36, current SteamOS or anything later.

## AppImage

The AppImage includes Qt for the settings app.

1. Download [strikers-linux-x86_64.AppImage](https://github.com/new-coke/strikers/releases/latest/download/strikers-linux-x86_64.AppImage) or [strikers-linux-arm64.AppImage](https://github.com/new-coke/strikers/releases/latest/download/strikers-linux-arm64.AppImage) and make it executable:

        chmod +x strikers-linux-x86_64.AppImage

2. Run it to open the settings app, press Disc Image... on the Game tab, choose your image and press Play. Run it with '--game' to skip the settings app.

'strikers.ini' and the logs go in '~/.config/strikers'. Portable mode is off.

## Archive

Its settings app needs your distro's Qt 6.

1. Unpack [strikers-linux-x86_64.tar.gz](https://github.com/new-coke/strikers/releases/latest/download/strikers-linux-x86_64.tar.gz) or [strikers-linux-arm64.tar.gz](https://github.com/new-coke/strikers/releases/latest/download/strikers-linux-arm64.tar.gz) to a folder you can write to.
2. Run 'strikers-settings', press Disc Image... on the Game tab, choose your image and press Play.

'strikers.ini' and the logs go in that folder.

## GameCube controller adapter

Install the udev rule, then replug the adapter. From the AppImage:

    ./strikers-linux-x86_64.AppImage --udev | sudo tee /etc/udev/rules.d/51-gamecube-adapter.rules && sudo udevadm control --reload-rules

From the archive's folder:

    sudo cp 51-gamecube-adapter.rules /etc/udev/rules.d/ && sudo udevadm control --reload-rules

## Saves

Saves go in '~/.local/share/Super Mario Strikers'.
