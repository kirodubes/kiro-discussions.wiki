# Gaming Tweak Tool

**You play. The app does the rest.** Gaming Tweak Tool gets your Arch Linux computer ready for games. Premium looks after it
while you play: full speed when a game starts, your best moments saved as a clip, your save games in a safe place.

![The live monitor of Gaming Tweak Tool Premium on a full screen](images/gaming/gtt-monitor-full.jpg)

**[Get Gaming Tweak Tool Premium on Ko-fi](https://ko-fi.com/s/e7acaa7bfb)**

Premium works with a donation, with a minimum. Your donation covers every update of the app. More pictures are on the
[website](https://kiroproject.be/gaming-tweak-tool.html).

**[See every screen of the app](Gaming-Tweak-Tool-Screens)**, free and Premium.

**Watch:** see it with real games

[![You play, the app does the rest: Gaming Tweak Tool Premium on Arch Linux](https://i.ytimg.com/vi/SUZawKdLoPY/hqdefault.jpg)](https://youtu.be/SUZawKdLoPY)

**Watch:** a tour of Gaming Tweak Tool Premium: Steam, games, MangoHud and a full-screen monitor (8:21)

[![Gaming Tweak Tool Premium tour: Steam, games, MangoHud and a full-screen monitor](https://i.ytimg.com/vi/Y9okyI2LPbo/hqdefault.jpg)](https://youtu.be/Y9okyI2LPbo)

## Start with the free app

- **Steam in one go:** it checks what Steam needs, tells you what is missing and sets it up: the 32-bit repository, the drivers that
  match your graphics card, Steam itself and GameMode.
- **57 games, emulators and game engines,** from 0 A.D. and SuperTuxKart to OpenTTD and Xonotic, each with Install and Play.
- **Plain words:** a small i next to every technical name tells you what it is, when you need it and what happens if you skip it.

| | |
|---|---|
| ![Every check green: ready for Steam](images/gaming/gtt-steam.jpg) | ![The Games page](images/gaming/gtt-games.jpg) |
| Every check green: ready for Steam | Pick a category, then Install |

On Kiro and KiroTux it opens with **Super + Ctrl + Shift + G**. Not installed yet?

```bash
sudo pacman -S gaming-tweak-tool
```

On another Arch system you add our repository first: the [project page](https://github.com/kirodubes/gaming-tweak-tool) shows how.

## What Premium adds

- **Clips of your best moments:** press Alt + F10 and the last 15, 30 or 60 seconds are saved with the name of your game. Alt + F9
  records for as long as you want.
- **A live monitor on your second screen,** in eleven looks. It opens by itself when a game starts and closes when you quit.
- **Full speed when you play:** Maximum performance, Balanced or Quiet, in one click or by itself with every game.
- **Your save games in a safe place:** one click, or after each game. The last five versions of each game are kept.
- **Launchers and tools:** Lutris, Heroic, Bottles, Prism Launcher, RetroArch, Discord and more, each with Install, Open and Remove.
- **QWERTY for your games:** your AZERTY or other layout comes back when you quit.
- **And more:** launch options for Steam, MangoHud, a controller test, benchmarks, and Revert All to put every setting back.

| | |
|---|---|
| ![The Record page](images/gaming/gtt-record.jpg) | ![The Monitor page in a dark colour set](images/gaming/gtt-monitor-dark.jpg) |
| Record: clips of your best moments | Monitor: eleven looks |
| ![The Game mode page](images/gaming/gtt-mode.jpg) | ![The Save games page](images/gaming/gtt-saves.jpg) |
| Game mode: by hand or with every game | Save games: back up and put back |
| ![The Launchers and tools page](images/gaming/gtt-launchers.jpg) | ![The Keyboard page](images/gaming/gtt-keyboard.jpg) |
| Launchers & tools | Keyboard: QWERTY while you play |

## Install Premium

Download the package after your donation, open a terminal in that folder and install it next to the free app:

```bash
sudo pacman -U gaming-tweak-tool-premium-*.pkg.tar.zst
```

Your menu entry and shortcut then open Premium.

## Good to know

- Works on Kiro, KiroTux and plain Arch Linux, in English and 13 other languages.
- The Monitor needs a second screen to open by itself.
- On Wayland desktops other than Cinnamon you put the two record commands under a key yourself; the Record page shows them.
- The keyboard switch works on X11 desktops, and on Wayland with Cinnamon, Hyprland, Niri and Wayfire. On Plasma you use the
  desktop's own settings.
- Some games with anti-cheat do not run on Linux, and no app can change that.

Questions? Ask on the [discussions board](https://github.com/kirodubes/kiro-discussions/discussions).
