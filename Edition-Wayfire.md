# Edition: Wayfire

**[Wayfire](https://wayfire.org/)** is a Wayland compositor with real 3D effects: a desktop cube, an overview of
every workspace (expo), wobbly windows, blur, window rotation and zoom. In KiroTux the windows tile by themselves,
and **waybar** (the bar), **mako** (notifications) and **Alacritty** (the terminal) take their colours from your
wallpaper with pywal.

![KiroTux Wayfire: Kirotux Wayfire Premium next to the keybindings](images/desktop/wayfire.webp)

More screenshots, dark and light, in the [Gallery](Gallery#wayfire).

**[Get KiroTux Wayfire on Ko-fi](https://ko-fi.com/s/3753d043e6)**

**Watch:** KIROTUX 013: Install KiroTux Wayfire, step by step in a VM (10:16)

[![KIROTUX 013: Install KiroTux Wayfire](https://i.ytimg.com/vi/QFcWx3gzeNo/hqdefault.jpg)](https://www.youtube.com/watch?v=QFcWx3gzeNo)

## What's on the desktop

- **Bar** (waybar) with the clock, volume, network, CPU and memory, and the system tray
- **App launchers:** fuzzel (Super + D or Super + Space) and the Kiro-Grid app grid
- **Notifications** with mako
- **Colours from the wallpaper:** Variety changes the wallpaper and the desktop recolours with it.
  Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash), Alt + W (selector);
  the same keys with Shift work too, and Alt + Shift + U recolours from the wallpaper you have now
- **Two keyboard layouts:** press left Ctrl + right Ctrl to switch
- **Logout menu** (Super + X) and **power menu** (Super + Shift + X)
- **Screenshots** with Print (region) and Super + Print (whole screen)
- **X11 apps** run through XWayland
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App)

## The effects

- **Expo:** tap Super for an overview of every workspace; Super + S shows every window
- **Desktop cube:** Ctrl + Alt + Left / Right turns your workspaces as a 3D cube, Ctrl + Alt + left-click drags it
- **Wobbly windows** when you move a window, and **blur** behind see-through windows
- **Zoom:** Super + scroll magnifies the desktop
- **Rotation:** Super + Ctrl + right-click rotates a window, Super + Ctrl + R puts it back

## Working with windows

New windows tile next to each other. Super + arrow keys move the focus, Super + Shift + Space floats a window or
tiles it again, Super + F goes fullscreen and Super + Alt + F maximizes. Super + left-click moves a window,
Super + right-click resizes it. Alt + Tab and Super + Tab switch between windows.

There are nine workspaces (Super + 1 to 9); Super + Ctrl + 1 to 9 moves a window there, and Super + Ctrl + arrow
keys move between workspaces.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Wayfire](Keybindings-Wayfire).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper.

- Wayfire: [Website](https://wayfire.org/) · [GitHub](https://github.com/WayfireWM/wayfire) ·
  [Configuration](https://github.com/WayfireWM/wayfire/wiki/Configuration)
- waybar: [GitHub](https://github.com/Alexays/Waybar)
- Arch Wiki: [Wayfire](https://wiki.archlinux.org/title/Wayfire)

## Releases

Newest first. The same list for every edition: [Release Notes](Release-Notes).

### v26.12.24 — December 24, 2026
**Why a new ISO:** a safer installer that types on your own keyboard, and the Print key works.

- **The installer types on the keyboard you pick:** before, it kept typing US QWERTY, so on another layout your password could turn
  out different at the login screen.
- **A crash in the installer is fixed:** it could close by itself on the partition page when you quickly changed the
  swap or the file system.
- **In French and Spanish** the "Go Back" button before the install starts reads right.
- **When memory runs low,** the system no longer closes your whole desktop.
- **The Print key works:** Print and Super + Print take a screenshot.
- **New keys:** Super + Ctrl + Space opens the wallpaper selector, and Super + Ctrl + L the lock-screen wallpaper picker.
- **Fresh software:** the newest premium app, Linux kernel and NVIDIA driver, and the December Arch updates.
- **Tested** in a virtual machine and on a real computer with Intel graphics, with real suspend, hibernate and wake-up.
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
  the middle screen only, or on the first and the third. One screen always keeps its bar.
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
  **Seasons** page, for nine occasions through the year. Each one shows a preview, and what is missing is downloaded for you. A theme also sets your Qt apps and the picture on the login screen. **Day and night** switches between
  two themes at the times you choose, or at sunrise and sunset for your city.
- **Welcome:** a Welcome page with your wallpaper, light or dark, display and Wi-Fi, and **Try it**: a short tour
  with the keys of your own desktop. The **Welcome tour** button brings it back any time.
- **New pages:** Wi-Fi, Bluetooth, Remove apps and Update & News. A **search field** (Ctrl + F) finds any setting.
- **Windows:** more for the window animations: **Fire** with your own flame colour, number and size of the flames;
  **Spin** with its own speed; and how to reach the wobbly windows, the cube and expo.
- **Wallpaper and login screen:** a wallpaper slideshow, and the login screen follows your wallpaper (or shows its
  own picture, or a different KiroTux painting every time).
- **Mouse & Touchpad:** a **hot corner** opens the overview of all your workspaces.
- **App placement:** per app, a workspace, a screen, floating in the middle, always tiled, or a little see-through.
- **Power:** on laptops that support it, stop charging at 80 % or 60 % so the battery lasts longer.
- **Displays:** an **Identify** button, resolutions listed from big to small, and correct placement with three or
  more screens.
- **Many fixes** around light and dark themes, forced themes and the app's own look.

#### A better installer
- **Dates, numbers and money follow your language,** not only the text. Formats you set by hand on the Location
  page are kept.
- **"Encrypt system" is easy to find:** the checkbox on the Erase disk page is bold and blue now.
- **Easier rescue:** on UEFI the root partition gets the systemd root partition type. systemd can then find your
  system on its own, even when the boot entry or `/etc/fstab` is broken.
- **A lighter installer:** it only carries the parts KiroTux uses. The GRUB / systemd-boot choice stays.
- **Tested** on a desktop with two screens: Spanish, encryption (LUKS2), systemd-boot, open drivers.

#### NVIDIA with two or more screens
- **What happened:** in certain cases, with NVIDIA's 620 driver (620.70.06 and 620.73.04), the screens stayed black
  after you logged in, while the desktop was running behind them. It is a bug in NVIDIA's driver, tracked by NVIDIA
  as bug 7126445 ([open-gpu-kernel-modules #1553](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1553)).
- **The fix:** KiroTux now sets one NVIDIA driver option, `opportunistic_flip_sync=0`, while the 620 driver is
  installed, on every NVIDIA boot line and in the live session. When NVIDIA ships a fixed driver, KiroTux removes it
  by itself on that update.
- **Already installed?** Run `sudo pacman -Syu`, then `sudo pacman -S kiro-hwd`, and reboot. Screen black right now?
  At the login screen press `Ctrl + Alt + F3` and do it from the text console. See [Known Issues](Known-Issues).

#### Also new
- **KiroTux wallpapers** and the **Surfn Kiro** icons come with the ISO; **AV1 video** plays smoothly.
- **One checksum file:** each ISO now comes with a single `.sha256` file (no more `.md5` and `.sha1`). See
  [Donate and Download](Donate-and-Download) for how to check it.
- **Fresh software:** kernel 7.3.6 (LTS 6.18.65 as backup), Wayfire 0.11, waybar 0.16, Firefox 161, Mesa 26.3 and
  the November Arch updates.
- **Packages:** `kiro-hwd` 26.11-05, `kirotux-calamares` 3.4.2.r20-4, `kirotux-calamares-config` 26.11-24,
  `kirotux-wayfire-premium` 26.11-19, `kiro-wayfire` 26.11-11, `kiro-wayland-dotfiles` 26.11-05, `wayfire` 0.11.0,
  `waybar` 0.16.0, `nvidia-utils` 620.73.04, `kirotux-wallpapers` 26.11-01, `kirotux-sddm-simplicity` 26.11-05,
  `kiro-system-files` 26.11-22, `archlinux-tweak-tool` 26.11-48.
- **Get it:** [KiroTux Wayfire on Ko-fi](https://ko-fi.com/s/3753d043e6).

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
- The waybar clock follows your language; workspace numbers on the bar; the bar stays up when the
  colours change; your wallpaper survives a re-login; new shortcuts (Super + K cheatsheet, Super + Shift + F / B / M,
  Super + Ctrl + A / L, Alt + volume keys).
- **Packages:** `kirotux-calamares-config` 26.11-1, `kiro-news` 26.11-02, `kirotux-news` 26.11-1, `kiro-gdrive`
  26.10-10, `archlinux-tweak-tool` 26.11-06; premium apps `kirotux-hyprland-premium` 26.10-27,
  `kirotux-niri-premium` 26.10-22, `kirotux-wayfire-premium` 26.10-13.

### v26.10.23 — October 23, 2026
**Why a new ISO:** the first KiroTux Wayfire release. Built on Kiro (the same packages, repositories and rolling
Arch Linux base), put together and tested as one ISO for the Wayfire compositor with its 3D effects and waybar.
- **Wayfire with the effects on:** desktop cube, expo overview of all workspaces, wobbly windows, blur, window
  rotation and zoom. Windows tile by themselves.
- **A desktop that follows the wallpaper:** waybar, mako notifications and Alacritty take their colours from the
  wallpaper. Variety changes it with Alt + N / P (next, previous), Alt + T (trash) and Alt + F (favorite), and
  every change recolours the desktop. The same keys with Shift do it too.
- **Two keyboard layouts:** press both Ctrl keys to switch between them. The layout you pick in the installer is
  the one you get on first login.
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
  It even comes up in a virtual machine without 3D.
- **A Wayland installer:** Calamares, with ext4 as the default and a choice of boot loader.
- **Wayland only,** with X11 apps running through XWayland.
- **Its own login screen, file-manager setup and KiroTux News**, which tells you when a new premium app or ISO is ready.
- **The premium settings app** (Ctrl + Alt + H): look, windows, placement, wallpaper, displays, keyboard, mouse and
  touchpad, keys, power, default apps, startup apps and presets. Light or Dark recolours your apps, waybar, mako
  and Alacritty together. See [Premium Settings App](Premium-Settings-App).
- **Packages:** `kiro-wayfire` 26.10-15 (the desktop config, also free on Kiro), `kirotux-wayfire-premium` 26.10-7
  (the settings app), `kirotux-sddm-simplicity`, `kirotux-thunar`, `kirotux-news`, `python-pywal16` 3.8.15.
- **Versions:** Wayfire 0.11.0, waybar 0.15.0, kernels `linux` 7.2.11 and `linux-lts` 6.18.57.
- **Tested on:** an NVIDIA desktop (RTX 2060, both screens on the NVIDIA card), an Intel desktop, an Intel + AMD
  laptop, QEMU and VirtualBox, on ext4.
