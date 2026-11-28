# Edition: Hyprland Noctalia

**[Hyprland](https://github.com/hyprwm/Hyprland)** is a tiling Wayland compositor with smooth animations.
**[Noctalia](https://github.com/noctalia-dev/noctalia)** is the desktop shell on top of it: the bar, app
launcher, control center, notifications, wallpaper, lock screen and session menu. Hyprland only places the windows;
everything else on screen is Noctalia.

![KiroTux Hyprland Noctalia desktop with the Noctalia control center open](images/desktop/hyprland-noctalia.webp)

More screenshots, dark and light, in the [Gallery](Gallery#hyprland-noctalia).

**[Get KiroTux Hyprland Noctalia on Ko-fi](https://ko-fi.com/s/affc718633)**

**Watch:** KIROTUX 009: KiroTux Hyprland Noctalia install walkthrough (19:55)

[![KIROTUX 009: KiroTux Hyprland Noctalia install walkthrough](https://i.ytimg.com/vi/NOeZ0SOOMQo/hqdefault.jpg)](https://www.youtube.com/watch?v=NOeZ0SOOMQo)

## What's on the desktop

- **Bar** with workspaces, the active window, media, system tray, clock and quick settings
- **App launcher** (Super + D or Super + Space)
- **Control center** (Super + S) and **Noctalia settings** (Super + Shift + S)
- **Wallpapers** through Variety (Alt + N for the next one) and the Noctalia wallpaper selector (Super + Shift + W)
- **Lock screen** (Super + Alt + L) and **logout menu** (Super + X)
- **Screenshots** with Print (region) and Super + Print (whole screen), saved to `~/Pictures/Screenshots` and
  copied to the clipboard
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App)

## Working with windows

Windows tile automatically. Super + arrow keys move focus; Super + Shift + arrow keys swap windows.
Super + Shift + Space toggles floating, Super + F goes fullscreen, and Super + G groups windows into tabs.

There are ten workspaces (Super + 1 to 0) and a scratchpad (Super + U).

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Hyprland Noctalia](Keybindings-Hyprland-Noctalia).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper.

- Hyprland: [GitHub](https://github.com/hyprwm/Hyprland) · [Hyprland wiki](https://wiki.hypr.land)
- Noctalia: [GitHub](https://github.com/noctalia-dev/noctalia) · [Noctalia docs](https://docs.noctalia.dev)
- Arch Wiki: [Hyprland](https://wiki.archlinux.org/title/Hyprland)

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
- Colours follow the wallpaper (Noctalia builds its palette from it); Noctalia 5.4 and
  Hyprland 0.57; Hyprland starts with its watchdog; KiroTux Drive preinstalled; left Ctrl + right Ctrl.
- **Packages:** `kirotux-calamares-config` 26.11-1, `kiro-news` 26.11-02, `kirotux-news` 26.11-1, `kiro-gdrive`
  26.10-10, `archlinux-tweak-tool` 26.11-06; premium apps `kirotux-hyprland-premium` 26.10-27,
  `kirotux-niri-premium` 26.10-22, `kirotux-wayfire-premium` 26.10-13.

### v26.10.16 — October 16, 2026
**Why a new ISO:** the first KiroTux Hyprland Noctalia release. Built on Kiro (the same packages, repositories and
rolling Arch Linux base), put together and tested as one ISO for Hyprland with the Noctalia shell.
- **Hyprland + Noctalia:** the Hyprland tiling compositor with Noctalia as the desktop shell: bar, app launcher,
  control center, dock, notifications, wallpaper and lock screen, in light or dark.
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
- **A Wayland installer:** Calamares, with ext4 (default), btrfs or xfs. The keyboard layout you pick is the one
  you get after the install.
- **Wayland only,** with X11 apps running through XWayland.
- **Its own login screen, file-manager setup and KiroTux News**, which tells you when a new premium app or ISO is ready.
- **The premium settings app** (Ctrl + Alt + H): Light or Dark switches your apps and Noctalia together, and the
  lock is Noctalia's own lock screen. See [Premium Settings App](Premium-Settings-App).
- **Packages:** `kiro-hyprland-noctalia` 26.10-04 and `kiro-noctalia` 26.10-03 (the desktop config, also free on
  Kiro), `kirotux-hyprland-premium` 26.10-18 (the settings app), `kirotux-sddm-simplicity`, `kirotux-thunar`,
  `kirotux-news`.
- **Versions:** Hyprland 0.56.2, Noctalia 5.3.0, kernels `linux` 7.2.9 and `linux-lts` 6.18.57.
- **Tested on:** QEMU, VirtualBox, an NVIDIA desktop (RTX 2060) with two screens, an Intel desktop and a hybrid
  Intel + AMD laptop.
