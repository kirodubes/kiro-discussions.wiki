# Edition: Niri Noctalia

**[Niri](https://github.com/YaLTeR/niri)** is a scrolling-tiling Wayland compositor: windows open side by side in
columns on an endless strip you scroll through, so a new window never squeezes the others.
**[Noctalia](https://github.com/noctalia-dev/noctalia)** is the desktop shell on top of it: the bar, app launcher,
control center, notifications, dock, wallpaper, lock screen and session menu, in light or dark.

![KiroTux Niri Noctalia: Kirotux Niri Premium next to the Noctalia settings](images/desktop/niri-noctalia.webp)

More screenshots, dark and light, in the [Gallery](Gallery#niri-noctalia).

**[Get KiroTux Niri Noctalia on Ko-fi](https://ko-fi.com/s/b537924811)**

**Watch:** KIROTUX 010: KiroTux Niri Noctalia install and first look (12:56)

[![KIROTUX 010: KiroTux Niri Noctalia install and first look](https://i.ytimg.com/vi/Pni5iiioUVo/hqdefault.jpg)](https://www.youtube.com/watch?v=Pni5iiioUVo)

## What's on the desktop

- **Bar** with workspaces, the active window, media, system tray, clock and quick settings
- **App launcher** (Super + D or Super + Space)
- **Control center** (Super + S) and **Noctalia settings** (Super + Shift + S)
- **Wallpapers** through the Noctalia wallpaper selector (Super + Shift + W)
- **Lock screen** (Super + Alt + L), **logout menu** (Super + X) and **power menu** (Super + Shift + X)
- **Screenshots** with Print (region), Ctrl + Print (whole screen) and Alt + Print (one window)
- **X11 apps** run through xwayland-satellite, which starts with the session
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App)

## Working with windows

Each new window opens as a column to the right. Super + Left / Right (or H, L) moves between columns,
Super + Up / Down (or K, J) between windows in a column, and Super + Ctrl + arrow keys move them.
Super + R cycles the column width, Super + F maximizes a column, Super + Shift + F goes fullscreen, Super + T
toggles floating and Super + W shows a column as tabs. Super + O opens the overview of all workspaces.

There are nine workspaces (Super + 1 to 9); Super + mouse wheel scrolls through them, and Super + Tab goes back
to the previous one.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Niri Noctalia](Keybindings-Niri-Noctalia).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper.

- Niri: [GitHub](https://github.com/YaLTeR/niri) · [Niri wiki](https://github.com/YaLTeR/niri/wiki)
- Noctalia: [GitHub](https://github.com/noctalia-dev/noctalia) · [Noctalia docs](https://docs.noctalia.dev)
- Arch Wiki: [Niri](https://wiki.archlinux.org/title/Niri)

## Releases

Newest first. The same list for every edition: [Release Notes](Release-Notes).

### v27.01.01 — December 26, 2026
**Why a new ISO:** The installer shows you what you are getting, and everything on the ISO is up to date. Already installed? No need to reinstall: update as usual. This ISO is for new installs.

- **A new installer slideshow** with real pictures, and a **Discover** button that shows everything on board, before or
  during the install.
- **A faster live start:** without an NVIDIA card you no longer wait up to 30 seconds.
- **The logout screen with more than one screen:** all screens go dark now, and you choose which one gets the buttons.
- **A new news page:** a picture with every item, and filters for the topics you like.
- **Fresh software:** the newest Linux kernels, the December firmware and the latest Arch updates.

Tested with a live start in a virtual machine. The installer is the same on every edition, and got full installs on other KiroTux editions.

### v26.12.24 — December 24, 2026
**Why a new ISO:** a safer installer that types on your own keyboard, and Noctalia 5.8.

- **The installer types on the keyboard you pick:** before, it kept typing US QWERTY, so on another layout your password could turn
  out different at the login screen.
- **A crash in the installer is fixed:** it could close by itself on the partition page when you quickly changed the
  swap or the file system.
- **On a small screen** the Install button stays in view on the last page.
- **In French and Spanish** the "Go Back" button before the install starts reads right.
- **When memory runs low,** the system no longer closes your whole desktop.
- **Noctalia 5.8,** the newest version of the bar and panels, and it keeps your notifications from the first login on.
- **Workspace keys work on Belgian AZERTY,** and Super + Ctrl + Space opens the wallpaper selector.
- **[Gaming Tweak Tool](Gaming-Tweak-Tool),** our free app that sets up Steam and GameMode, is on the ISO: Super + Ctrl + Shift + G opens it.
- **Fresh software:** the newest premium app, Linux kernel and NVIDIA driver, and the December Arch updates.
- **Tested** in a virtual machine.
- **Already installed?** No need to reinstall: update as usual (`sudo pacman -Syu`), and the same software comes to you.

### v26.12.01 — December 1, 2026
**Why a new ISO:** a fix for NVIDIA cards at startup: the login screen now waits until the graphics driver is ready.
Plus new screen features in the premium settings app.

#### NVIDIA: the login screen waits for the driver
- **What happened:** on some starts the login screen came up before NVIDIA's driver was ready and stayed black, on
  the live ISO or after install.
- **Now:** the login screen waits until the driver is ready, on the live ISO and after install. The wait is a
  fraction of a second. Existing installs get the same fix with the next update (`sudo pacman -Syu`).

#### The premium settings app (Ctrl + Alt + H)
- **Bar on this screen:** with two or more screens, the Displays page has a switch per screen, so the bar can sit on
  the middle screen only, or on the first and the third. One screen always keeps its bar. When you also use Hyprland
  Noctalia, it follows the same choice.
- **Arrange your screens** by dragging numbered boxes into the order they have on your desk. Screens can also go
  above or below each other. The number on each box is the number **Identify** shows on that screen.
- **Welcome** now starts with your screen (resolution and size), then Wi-Fi, and with two or more screens you can
  place each extra screen and identify it there.

#### Fresh software
- The latest Arch updates and a newer backup kernel (LTS 6.18.66).
- **Tested** on an NVIDIA desktop with three screens.

### v26.11.28 — November 28, 2026
**Why a new ISO:** a month of new features in the premium settings app, a better installer and fresh software,
plus a fix for NVIDIA's new driver, which in certain cases left the screens black after login with two or more
screens.

#### The premium settings app (Ctrl + Alt + H)
- **Themes:** save your whole look, or pick one of 242 ready-made themes: 62 for every day and 180 on the
  **Seasons** page, for nine occasions through the year. Each one shows a preview, and what is missing is downloaded for you. A theme also sets your Qt apps and the picture on the login screen. **Kiro default** puts everything
  back the way it was installed.
- **Welcome:** a Welcome page with your wallpaper, colours, display and Wi-Fi, and **Try it**: a short tour with the
  keys of your own desktop. The **Welcome tour** button brings it back any time.
- **New pages:** Wi-Fi, Bluetooth, Remove apps and Update & News. A **search field** (Ctrl + F) finds any setting.
- **Power:** choose when the screen locks, turns off and the computer sleeps.
- **Day and night** at sunrise and sunset for your city, worked out on your computer.
- **Displays:** an **Identify** button, resolutions listed from big to small, and correct placement with three or
  more screens.
- **Many fixes** around light and dark themes, forced themes and app placement.

#### A better installer
- **Dates, numbers and money follow your language,** not only the text. Formats you set by hand on the Location
  page are kept.
- **"Encrypt system" is easy to find:** the checkbox on the Erase disk page is bold and blue now.
- **Easier rescue:** on UEFI the root partition gets the systemd root partition type. systemd can then find your
  system on its own, even when the boot entry or `/etc/fstab` is broken.
- **A lighter installer:** it only carries the parts KiroTux uses. The GRUB / systemd-boot choice stays.

#### NVIDIA with two or more screens
- **What happened:** in certain cases, with NVIDIA's 620 driver (620.70.06 and 620.73.04), the screens stayed black
  after you logged in, while the desktop was running behind them. It is a bug in NVIDIA's driver, tracked by NVIDIA
  as bug 7126445 ([open-gpu-kernel-modules #1553](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1553)).
- **The fix:** KiroTux now sets one NVIDIA driver option, `opportunistic_flip_sync=0`, while the 620 driver is
  installed, on every NVIDIA boot line and in the live session. When NVIDIA ships a fixed driver, KiroTux removes it
  by itself on that update.
- **Tested** on an RTX 2060 with two screens (boot line 2, ext4, swap with hibernation, systemd-boot, Italian): a
  picture on both screens.
- **Already installed?** Run `sudo pacman -Syu`, then `sudo pacman -S kiro-hwd`, and reboot. Screen black right now?
  At the login screen press `Ctrl + Alt + F3` and do it from the text console. See [Known Issues](Known-Issues).

#### Also new
- **KiroTux wallpapers** and the **Surfn Kiro** icons come with the ISO; **AV1 video** plays smoothly.
- **One checksum file:** each ISO now comes with a single `.sha256` file (no more `.md5` and `.sha1`). See
  [Donate and Download](Donate-and-Download) for how to check it.
- **Fresh software:** kernel 7.3.6 (LTS 6.18.65 as backup), niri 26.04, Noctalia 5.6, Firefox 161, Mesa 26.3 and the
  November Arch updates.
- **Packages:** `kiro-hwd` 26.11-05, `kirotux-calamares` 3.4.2.r20-4, `kirotux-calamares-config` 26.11-24,
  `kirotux-niri-premium` 26.11-21, `kiro-niri-noctalia` 26.11-05, `kiro-noctalia` 26.11-02, `noctalia` 5.6.0,
  `niri` 26.04, `nvidia-utils` 620.73.04, `kirotux-wallpapers` 26.11-01, `kirotux-sddm-simplicity` 26.11-05,
  `kiro-system-files` 26.11-22, `archlinux-tweak-tool` 26.11-48.
- **Get it:** [KiroTux Niri Noctalia on Ko-fi](https://ko-fi.com/s/b537924811).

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
- Colours follow the wallpaper; Noctalia 5.4; new shortcuts; two keyboard layouts work again;
  KiroTux Drive preinstalled; left Ctrl + right Ctrl.
- **Packages:** `kirotux-calamares-config` 26.11-1, `kiro-news` 26.11-02, `kirotux-news` 26.11-1, `kiro-gdrive`
  26.10-10, `archlinux-tweak-tool` 26.11-06; premium apps `kirotux-hyprland-premium` 26.10-27,
  `kirotux-niri-premium` 26.10-22, `kirotux-wayfire-premium` 26.10-13.

### v26.10.17 — October 17, 2026
**Why a new ISO:** the first KiroTux Niri Noctalia release. Built on Kiro (the same packages, repositories and
rolling Arch Linux base), put together and tested as one ISO for the Niri scrolling compositor with the Noctalia shell.
- **Niri + Noctalia:** windows sit side by side on an endless strip you scroll through, with Noctalia as the desktop
  shell: bar, app launcher, control center, dock, notifications, wallpaper and lock screen, in light or dark.
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
- **A Wayland installer:** Calamares, with ext4 as the default. The keyboard layout you pick is the one you get
  after the install.
- **Wayland only,** with X11 apps running through xwayland-satellite.
- **Wallpaper, clipboard and notification keys:** Variety on Alt + N (next), Alt + P (previous), Alt + F
  (favorite) and Alt + W (selector); clipboard history on Super + Shift + C, the notification center on
  Super + Shift + N.
- **Its own login screen, file-manager setup and KiroTux News**, which tells you when a new premium app or ISO is ready.
- **The premium settings app** (Ctrl + Alt + H): Light or Dark switches your apps and Noctalia together. See
  [Premium Settings App](Premium-Settings-App).
- **Packages:** `kiro-niri-noctalia` 26.10-12 and `kiro-noctalia` 26.10-03 (the desktop config, also free on Kiro),
  `kirotux-niri-premium` 26.10-11 (the settings app), `kirotux-sddm-simplicity`, `kirotux-thunar`, `kirotux-news`.
- **Versions:** Niri 26.04, Noctalia 5.3.0, kernels `linux` 7.2.10 and `linux-lts` 6.18.57.
- **Tested on:** QEMU, VirtualBox, an NVIDIA desktop (RTX 2060), an Intel desktop and a hybrid Intel + AMD laptop, on
  ext4, encrypted ext4 and btrfs.
