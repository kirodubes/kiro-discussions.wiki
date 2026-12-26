# Edition: Hyprland Impasto

**[Hyprland](https://github.com/hyprwm/Hyprland)** is a tiling Wayland compositor with smooth animations.
**[impasto](https://github.com/andreumassanet/impasto)** is the desktop shell on top of it: an island bar at the top,
control center, app launcher, workspace overview, notifications, lock screen and desktop widgets, with a liquid-glass
look. Hyprland only places the windows; everything else on screen is impasto. impasto takes its palette from the
wallpaper, and the bar, the panels, Alacritty and your GTK and Qt apps recolour with it.

impasto is made by Andreu Massanet and is free software (GPL-3.0). KiroTux packages it with Kiro's keys, apps and
wallpapers.

![KiroTux Hyprland Impasto desktop with Alacritty and Thunar under the island bar](images/desktop/hyprland-impasto.webp)

More screenshots in the [Gallery](Gallery#hyprland-impasto).

**[Get KiroTux Hyprland Impasto on Ko-fi](https://ko-fi.com/s/a50edacc98)**

**Watch:** KIROTUX 60: Install KiroTux Hyprland Impasto: glass look, widgets and 242 one-click themes (18:19)

[![KIROTUX 60: Install KiroTux Hyprland Impasto](https://i.ytimg.com/vi/YiFVlZ5E1xI/hqdefault.jpg)](https://www.youtube.com/watch?v=YiFVlZ5E1xI)

**Watch:** KIROTUX 015: KiroTux Hyprland Impasto is here: glassy desktop, widgets, wallpaper colours (2:47)

[![KIROTUX 015: KiroTux Hyprland Impasto is here](https://i.ytimg.com/vi/Mqlz8QkReho/hqdefault.jpg)](https://www.youtube.com/watch?v=Mqlz8QkReho)

## What's on the desktop

- **Island bar** at the top with workspaces, search, clock and status icons (Super + Ctrl + B hides it)
- **App launcher** (Super + Space or Super + D)
- **Control center** (Super + S) for Wi-Fi, Bluetooth, sound, brightness and the session, and **impasto's Settings**
  (Super + Shift + S)
- **Workspace overview** (Super + Alt + Tab)
- **Desktop widgets**: clock, weather, calendar, battery, volume, brightness, timer and music (Super + Ctrl + W hides
  or shows them)
- **Your desk**: notes (Super + Alt + N), a task board (Super + Alt + K), games (Super + Alt + G) and a small pet
  (Super + Alt + Shift + P)
- **Colours from the wallpaper**: Variety changes the wallpaper (Alt + N for the next one) and the colours follow;
  the palette picker is on Super + Alt + P
- **Default wallpaper**: the Kiro valley, painted in impasto's style
- **Lock screen** (Super + Alt + L), **session menu** (Super + Alt + X) and the Kiro **logout menu** (Super + X)
- **Screenshots** with Print (region), Super + Print (whole screen) and Super + Alt + S (the capture surface)
- **Num Lock** is on when you log in
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App#kirotux-hyprland-premium-on-impasto)

## Working with windows

Windows tile automatically. Super + arrow keys move focus; Super + Shift + arrow keys move the window.
Super + Shift + Space toggles floating, Super + F goes fullscreen, and Super + G groups windows into tabs.

There are ten workspaces (Super + 1 to 0) and a scratchpad (Super + U).

## Keys

The defaults are the Kiro keys, with impasto's panels on Super + Alt. Every key can be remapped in impasto's
Settings → Keys. Press **Super + Alt + H** for impasto's searchable list of every key, or **Super + Ctrl + S** for
the Kiro keybindings cheat sheet. All default keys are on [Keybindings: Hyprland Impasto](Keybindings-Hyprland-Impasto).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper.

- Hyprland: [GitHub](https://github.com/hyprwm/Hyprland) · [Hyprland wiki](https://wiki.hypr.land)
- impasto: [GitHub](https://github.com/andreumassanet/impasto)
- Arch Wiki: [Hyprland](https://wiki.archlinux.org/title/Hyprland)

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
**Why a new ISO:** a safer installer that types on your own keyboard, and Impasto settings that keep up with updates.

- **The installer types on the keyboard you pick:** before, it kept typing US QWERTY, so on another layout your password could turn
  out different at the login screen.
- **A crash in the installer is fixed:** it could close by itself on the partition page when you quickly changed the
  swap or the file system.
- **In French and Spanish** the "Go Back" button before the install starts reads right.
- **When memory runs low,** the system no longer closes your whole desktop.
- **Updates reach your desktop:** new Kiro defaults for Impasto now come with an update; a config you edited yourself is left alone.
- **New key:** Super + Ctrl + Space opens the wallpaper selector.
- **[Gaming Tweak Tool](Gaming-Tweak-Tool),** our free app that sets up Steam and GameMode, is on the ISO: Super + Ctrl + Shift + G opens it.
- **Fresh software:** the newest premium app, Linux kernel and NVIDIA driver, and the December Arch updates.
- **Tested** on a real computer with an NVIDIA card and three screens, with real suspend, hibernate and wake-up.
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
  the middle screen only, or on the first and the third. One screen always keeps its bar. Your notifications and the
  bar's pop-ups always appear on a screen that still has a bar.
- **Keep** on the Displays page keeps your new screen order, and on a new install the app's settings work right
  away, not only after the next login.
- **Arrange your screens** by dragging numbered boxes into the order they have on your desk. Screens can also go
  above or below each other. The number on each box is the number **Identify** shows on that screen.
- **Welcome** now starts with your screen (resolution and size), then Wi-Fi, and with two or more screens you can
  place each extra screen and identify it there.

#### Fresh software
- The latest Arch updates and a newer backup kernel (LTS 6.18.66).
- **Tested** on an NVIDIA desktop with three screens.

### v26.11.28 — November 28, 2026
**Why a new ISO:** the first update since the launch: impasto 0.6.3, a month of new features in the premium
settings app, a better installer and fresh software, plus a fix for NVIDIA's new driver, which in certain cases left
the screens black after login with two or more screens.

#### impasto
- **impasto 0.6.3**, the newest upstream release, with a Kiro patch that keeps the shell readable on light
  wallpapers.
- **Notifications** are wider and follow the size of your screen.
- **The screen turns off after 15 minutes idle**, like on Kiro.

#### The premium settings app (Ctrl + Alt + H)
- **Themes:** save your whole look, or pick one of 242 ready-made themes: 62 for every day and 180 on the
  **Seasons** page, for nine occasions through the year. Each one shows a preview, and what is missing is downloaded for you. A theme also sets your Qt apps and the picture on the login screen. **Day and night** switches at the
  times you choose, or at sunrise and sunset for your city.
- **Welcome:** a Welcome page with your wallpaper, colours, display and Wi-Fi, and **Try it**: a short tour with the
  keys of your own desktop. The **Welcome tour** button brings it back any time.
- **New pages:** Wi-Fi, Bluetooth, Remove apps and Update & News. A **search field** (Ctrl + F) finds any setting.
- **Power:** on laptops that support it, stop charging at 80 % or 60 % so the battery lasts longer.
- **Login screen:** the wallpaper you apply also goes to the login screen, or a different KiroTux painting every
  time.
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
- **Tested** on an RTX 2060 with two screens (boot line 2, btrfs + encryption + encrypted swap, GRUB, Brazilian
  Portuguese): a picture on both screens.
- **Already installed?** Run `sudo pacman -Syu`, then `sudo pacman -S kiro-hwd`, and reboot. Screen black right now?
  At the login screen press `Ctrl + Alt + F3` and do it from the text console. See [Known Issues](Known-Issues).

#### Also new
- **KiroTux wallpapers** and the **Surfn Kiro** icons come with the ISO; **AV1 video** plays smoothly.
- **One checksum file:** each ISO now comes with a single `.sha256` file (no more `.md5` and `.sha1`). See
  [Donate and Download](Donate-and-Download) for how to check it.
- **Fresh software:** kernel 7.3.6 (LTS 6.18.65 as backup), Hyprland 0.57.2, Quickshell 0.3.2, Firefox 161, Mesa
  26.3 and the November Arch updates.
- **Packages:** `kiro-hwd` 26.11-05, `kirotux-calamares` 3.4.2.r20-4, `kirotux-calamares-config` 26.11-24,
  `kirotux-hyprland-premium` 26.11-32, `kiro-hyprland-impasto` 26.11-17, `hyprland` 0.57.2, `quickshell` 0.3.2,
  `hyprglass` 1.2.0, `nvidia-utils` 620.73.04, `kirotux-wallpapers` 26.11-01, `kirotux-sddm-simplicity` 26.11-05,
  `kiro-system-files` 26.11-22, `archlinux-tweak-tool` 26.11-48.
- **Get it:** [KiroTux Hyprland Impasto on Ko-fi](https://ko-fi.com/s/a50edacc98). impasto is made by
  [andreumassanet/impasto](https://github.com/andreumassanet/impasto) (GPL-3.0).

### v26.11.04 — November 4, 2026
**Why a new ISO:** the first KiroTux Hyprland Impasto release: Hyprland with the impasto desktop shell, built on Kiro
and tested as one ISO.
- **Hyprland + impasto:** the Hyprland tiling compositor with impasto as the desktop shell: an island bar, control
  center, app launcher, overview, notifications, lock screen and desktop widgets, with its own notes, tasks and games
  panels and a liquid-glass look. impasto is made by Andreu Massanet (GPL-3.0); Kiro ships it as a package.
- **Colours follow the wallpaper:** impasto builds its palette from the wallpaper, and the bar, panels, Alacritty and
  your GTK and Qt apps recolour with it. Variety changes the wallpaper (Alt + N), and the colours follow every change.
- **A painted Kiro wallpaper:** the Kiro valley, painted in impasto's style.
- **Every key can be changed:** impasto's Settings lists the key bindings and lets you remap them. The defaults are
  the Kiro keys, with impasto's panels on Super + Alt.
- **Num Lock is on when you log in.**
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
- **A Wayland installer:** Calamares (Qt6), with ext4 as the default file system and GRUB or systemd-boot.
- **The premium settings app** (Ctrl + Alt + H): look, windows, wallpaper, displays, keyboard, power and more. Where
  impasto already has a setting (idle, lock, night light, window look, keyboard layout, screens), the app hands you
  over to impasto, so the two never fight.
- **NVIDIA:** boot line 3 installs the right NVIDIA driver during the install, including PRIME on hybrid laptops.
- **Tested on real hardware:** an Intel desktop, an NVIDIA RTX desktop with two screens, an Intel + NVIDIA
  (Optimus) laptop and an Intel + AMD laptop, plus a QEMU virtual machine.
- **Fresh software:** kernel 7.2.14 (LTS 6.18.60 as backup), Hyprland 0.57.1, Firefox 159 and the November Arch
  updates, with the October AMD microcode.
- **Packages:** `kiro-hyprland-impasto` 26.11-10 (impasto v0.6.0), `kirotux-hyprland-premium` 26.11-07,
  `hyprland` 0.57.1, `quickshell` 0.3.2, `awww` 0.12.1, `hyprglass` 1.1.1, `hypr-dynamic-cursors`,
  `kirotux-calamares` 3.4.2.r20-3, `kirotux-calamares-config` 26.11-21, `kiro-news` 26.11-06,
  `kirotux-news` 26.11-04, `kiro-gdrive` 26.10-10, `archlinux-tweak-tool` 26.11-15.
- **Get it:** [KiroTux Hyprland Impasto on Ko-fi](https://ko-fi.com/s/a50edacc98).
