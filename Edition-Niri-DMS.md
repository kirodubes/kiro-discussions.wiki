# Edition: Niri DMS

**[Niri](https://github.com/YaLTeR/niri)** is a scrolling-tiling Wayland compositor: windows open side by side in
columns on an endless strip you scroll through, so a new window never squeezes the others.
**[DankMaterialShell (DMS)](https://github.com/AvengeMedia/DankMaterialShell)** is the desktop shell on top of it:
the bar, app launcher, control center, notification center, clipboard history and lock screen.

![KiroTux Niri DMS desktop with the settings and the control center open](images/desktop/niri-dms.webp)

More screenshots in the [Gallery](Gallery#niri-dms).

**[Get KiroTux Niri DMS on Ko-fi](https://ko-fi.com/s/b8f11814a2)**

**Watch:** KIROTUX 006: Niri scrolling tiling on KiroTux (1:18)

[![KIROTUX 006: Niri scrolling tiling on KiroTux](https://i.ytimg.com/vi/3NOkXQFlZxY/hqdefault.jpg)](https://www.youtube.com/watch?v=3NOkXQFlZxY)

## What's on the desktop

- **Bar** with workspaces, system tray, clock and quick settings
- **App launcher** (Super + D or Super + Space)
- **Control center** (Super + S) and **settings** (Super + Shift + S)
- **Notification center** (Super + Shift + N) and **clipboard history** (Super + Shift + C)
- **Wallpapers** through Variety (Alt + N for the next one) and the DMS wallpaper browser (Super + Shift + W)
- **Screenshots** with Print (region), Ctrl + Print (whole screen) and Alt + Print (one window)
- **X11 apps** run through xwayland-satellite, which starts with the session
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App)

## Working with windows

Each new window opens as a column to the right. Super + Left / Right (or H, L) moves between columns,
Super + Up / Down (or K, J) between windows in a column, and Super + Ctrl + arrow keys move them.
Super + R cycles the column width, Super + F maximizes a column, Super + Shift + F goes fullscreen, Super + T
toggles floating and Super + W shows a column as tabs. Super + O opens the overview of all workspaces.

There are nine workspaces (Super + 1 to 9); Super + mouse wheel scrolls through them.

Press **Super + Shift + /** for Niri's own overlay of the keys. All keys are on
[Keybindings: Niri DMS](Keybindings-Niri-DMS).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper.

- Niri: [GitHub](https://github.com/YaLTeR/niri) · [Niri wiki](https://github.com/YaLTeR/niri/wiki)
- DankMaterialShell: [GitHub](https://github.com/AvengeMedia/DankMaterialShell) · [Dank Linux docs](https://danklinux.com/docs)
- Arch Wiki: [Niri](https://wiki.archlinux.org/title/Niri)

## Releases

Newest first. The same list for every edition: [Release Notes](Release-Notes).

### v26.11.01 — November 1, 2026
**Why a new ISO:** the November release of all five editions: everything now follows your language, and the
installer gets a clearer boot-loader choice.

**For every edition**
- **Everything speaks your language:** the premium settings app, the Arch Linux Tweak Tool, KiroTux Drive, Kiro ISO
  Builder and Kiro News come in 14 languages: English, Dutch, German, French, Spanish, Italian, Brazilian Portuguese, Polish, Romanian, Hungarian, Turkish, Russian, Japanese and simplified Chinese. They follow your system language from the first start; the
  language menu at the top right of each app picks another. KiroTux News items are translated too.
- **A clearer boot-loader choice in the installer:** GRUB (recommended) and systemd-boot as two cards side by side,
  each with a short summary. See [Installation](Installation).
- **The premium app opens one window:** Ctrl + Alt + H while it is open brings it to the front.
- **Fresh software:** kernel 7.2.11 (`linux-lts` 6.18.60 as backup), Firefox 159 and the November Arch updates.
- **Tested on:** an NVIDIA desktop (RTX 2060, both GRUB and systemd-boot, ext4, btrfs and xfs) and an Intel desktop;
  every edition installed and checked in two system languages.

**This edition**
- Colours follow the wallpaper from the first login; DankMaterialShell 2.0; new shortcuts; two keyboard
  layouts work again after you pick them in the premium app; X11 apps start again on an installed system; the
  installer opens as a normal tiled window on real hardware; KiroTux Drive preinstalled; left Ctrl + right Ctrl.
- **Packages:** `kirotux-calamares-config` 26.11-1, `kiro-news` 26.11-02, `kirotux-news` 26.11-1, `kiro-gdrive`
  26.10-10, `archlinux-tweak-tool` 26.11-06; premium apps `kirotux-hyprland-premium` 26.10-27,
  `kirotux-niri-premium` 26.10-22, `kirotux-wayfire-premium` 26.10-13.

### v26.10.11 — October 11, 2026
**Why a new ISO:** the first KiroTux Niri DMS release. Built on Kiro (the same packages, repositories and rolling
Arch Linux base), put together and tested as one ISO for the Niri scrolling compositor.
- **Niri + DankMaterialShell (DMS):** windows sit side by side on an endless strip you scroll through, with DMS
  as the desktop shell: bar, app launcher, control center, notification center, clipboard history and lock screen.
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
- **A Wayland installer:** Calamares, with ext4 (default), btrfs or xfs. The keyboard layout you pick is the one
  you get after the install.
- **Wayland only,** with X11 apps running through xwayland-satellite.
- **Its own login screen, file-manager setup and KiroTux News**, which tells you when a new premium app or ISO is ready.
- **The premium settings app** (Ctrl + Alt + H). See [Premium Settings App](Premium-Settings-App).
- **Packages:** `kiro-niri-dms` 26.10-10 (the desktop config, also free on Kiro), `kirotux-niri-premium` 26.10-9
  (the settings app), `kirotux-sddm-simplicity`, `kirotux-thunar`, `kirotux-news`.
- **Versions:** Niri 26.04, DankMaterialShell 1.6.3, kernels `linux` 7.2.9 and `linux-lts` 6.18.55.
- **Tested on:** QEMU, an NVIDIA desktop (RTX 2060), an Intel desktop and a hybrid Intel + AMD laptop.
