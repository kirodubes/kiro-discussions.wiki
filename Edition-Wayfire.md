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
