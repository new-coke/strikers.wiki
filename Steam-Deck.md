1. In Desktop Mode, download [strikers-linux-x86_64.AppImage](https://github.com/new-coke/strikers/releases/latest/download/strikers-linux-x86_64.AppImage) to a folder such as '~/Games'.
2. Right-click it, choose Properties > Permissions and tick Is executable.
3. Open it, choose your disc image under Game > Disc Image... and save.
4. In Steam, choose Games > Add a Non-Steam Game to My Library, press Browse..., set the file type to All Files and add the AppImage.
5. In its Steam Properties, set Launch Options to '--game'.
6. Return to Game Mode and start it from your library.

'strikers.ini' and the logs go in '~/.config/strikers', and saves in '~/.local/share/Super Mario Strikers'.

Or unpack [strikers-linux-x86_64.tar.gz](https://github.com/new-coke/strikers/releases/latest/download/strikers-linux-x86_64.tar.gz) to a folder you can write to, run 'strikers-settings', and add 'strikers' to Steam instead.

In Game Mode the game starts fullscreen; 'fullscreen = 0' in 'strikers.ini' opens a window instead. It renders at the panel's 800 lines whether docked or not, unless 'res_scale' is set. Button prompts show the Deck's buttons.

The frame limit follows the refresh rate set in the Quick Access menu.
