# Edition: Hyprland Caelestia

**[Hyprland](https://github.com/hyprwm/Hyprland)** is a tiling Wayland compositor with smooth animations.
**[Caelestia](https://github.com/caelestia-dots/shell)** is the desktop shell on top of it: the bar, app launcher,
dashboard, notifications, lock screen, wallpaper and a colour scheme taken from the wallpaper. Hyprland only places
the windows; everything else on screen is Caelestia.

![KiroTux Hyprland Caelestia desktop with the app launcher open on the Kiro valley](images/desktop/hyprland-caelestia.webp)

More screenshots, dark and light, in the [Gallery](Gallery#hyprland-caelestia).

**[Get KiroTux Hyprland Caelestia on Ko-fi](https://ko-fi.com/s/90ab737444)**

**Watch:** KIROTUX 016: KiroTux Hyprland Caelestia: install and first look at the new Quickshell desktop (11:56)

[![KIROTUX 016: KiroTux Hyprland Caelestia: install and first look at the new Quickshell desktop](https://i.ytimg.com/vi/G1-YtF359Nw/hqdefault.jpg)](https://www.youtube.com/watch?v=G1-YtF359Nw)

**Watch:** KIROTUX 017: KiroTux Hyprland Caelestia hands-on: dashboard, wallpapers, premium app on two screens (21:43)

[![KIROTUX 017: KiroTux Hyprland Caelestia hands-on](https://i.ytimg.com/vi/63DIJX_kUAY/hqdefault.jpg)](https://www.youtube.com/watch?v=63DIJX_kUAY)

## What's on the desktop

- **Bar** on the left side with workspaces, status icons and the clock
- **App launcher** (Super + D or Super + Space); type `>wallpaper` in it to pick a wallpaper
- **Dashboard** (Super + S) with weather, calendar, media and system load, and **Caelestia settings**
  (Super + Shift + S)
- **Notifications sidebar** (Super + N) and **clipboard history** (Super + Alt + V)
- **Colours from the wallpaper**: the bar, the panels, your GTK apps and the terminal take their colours from the
  wallpaper, and you keep dark mode. Variety changes the wallpaper (Alt + N for the next one) and the colours follow;
  Super + Shift + W picks a random Kiro wallpaper
- **Lock screen** (Super + Alt + L) and **logout menu** (Super + X)
- **The screen turns off after 15 minutes** of no use; it does not lock by itself. Lock it yourself with
  Super + Alt + L
- **Screenshots** with Print (region) and Super + Print (whole screen), saved to `~/Pictures/Screenshots` and
  copied to the clipboard
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App)

![The Caelestia lock screen: weather, clock, password field, system load and notifications](images/desktop/hyprland-caelestia-lock.webp)

## Working with windows

Windows tile automatically. Super + arrow keys move focus; Super + Shift + arrow keys swap windows.
Super + Shift + Space toggles floating, Super + F goes fullscreen, and Super + G groups windows into tabs.

There are ten workspaces (Super + 1 to 0) and a scratchpad (Super + U).

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Hyprland Caelestia](Keybindings-Hyprland-Caelestia).

If the shell ever looks stuck, **Super + Ctrl + Alt + R** restarts Caelestia without logging out.

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper.

- Hyprland: [GitHub](https://github.com/hyprwm/Hyprland) · [Hyprland wiki](https://wiki.hypr.land)
- Caelestia: [shell on GitHub](https://github.com/caelestia-dots/shell) · [CLI on GitHub](https://github.com/caelestia-dots/cli),
  made by soramane and the caelestia-dots contributors, free software (GPL-3.0). KiroTux uses Kiro's own Hyprland
  keys and apps with it, not the Caelestia dotfiles.
- Arch Wiki: [Hyprland](https://wiki.archlinux.org/title/Hyprland)

## Releases

Newest first. The same list for every edition: [Release Notes](Release-Notes).

### v27.01.01 — December 26, 2026
**Why a new ISO:** The installer shows you what you are getting, and everything on the ISO is up to date. Already installed? No need to reinstall: update as usual. This ISO is for new installs.

- **A new installer slideshow** with real pictures, and a **Discover** button that shows everything on board, before or
  during the install.
- **Gaming Tweak Tool is on board:** it sets up Steam and the right drivers for your graphics card, with 57 games one click
  away. You don't play? Untick it on the Extras page.
- **A faster live start:** without an NVIDIA card you no longer wait up to 30 seconds.
- **The logout screen with more than one screen:** all screens go dark now, and you choose which one gets the buttons.
- **A new news page:** a picture with every item, and filters for the topics you like.
- **Fresh software:** the newest Linux kernels, the December firmware and the latest Arch updates.

Tested with a live start in a virtual machine. The installer is the same on every edition, and got full installs on other KiroTux editions.

### v26.12.24 — December 24, 2026
**Why a new ISO:** a safer installer that types on your own keyboard.

- **The installer types on the keyboard you pick:** before, it kept typing US QWERTY, so on another layout your password could turn
  out different at the login screen.
- **A crash in the installer is fixed:** it could close by itself on the partition page when you quickly changed the
  swap or the file system.
- **In French and Spanish** the "Go Back" button before the install starts reads right.
- **When memory runs low,** the system no longer closes your whole desktop.
- **New key:** Super + Ctrl + Space opens the wallpaper selector; it no longer swaps two windows.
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
- **Arrange your screens** by dragging numbered boxes into the order they have on your desk. Screens can also go
  above or below each other. The number on each box is the number **Identify** shows on that screen.
- **Welcome** now starts with your screen (resolution and size), then Wi-Fi, and with two or more screens you can
  place each extra screen and identify it there.

#### Fresh software
- The latest Arch updates and a newer backup kernel (LTS 6.18.66).
- **Tested** on an NVIDIA desktop with three screens.

### v26.11.28 — November 28, 2026
**Why a new ISO:** the first update since the launch: a month of new features in the premium settings app, a better
installer and fresh software, plus a fix for NVIDIA's new driver, which in certain cases left the screens black after
login with two or more screens.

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
- **Tested** on an RTX 2060 with two screens with the **NVIDIA auto-detect** boot line (line 3), xfs, a swap file,
  systemd-boot and Polish: a picture on both screens.
- **Already installed?** Run `sudo pacman -Syu`, then `sudo pacman -S kiro-hwd`, and reboot. Screen black right now?
  At the login screen press `Ctrl + Alt + F3` and do it from the text console. See [Known Issues](Known-Issues).

#### Also new
- **Surfn Kiro icons** by default, and the **KiroTux wallpapers** come with the ISO; **AV1 video** plays smoothly.
- **One checksum file:** each ISO now comes with a single `.sha256` file (no more `.md5` and `.sha1`). See
  [Donate and Download](Donate-and-Download) for how to check it.
- **Fresh software:** kernel 7.3.6 (LTS 6.18.65 as backup), Hyprland 0.57.2, Caelestia 2.5.0, Firefox 161, Mesa 26.3
  and the November Arch updates.
- **Packages:** `kiro-hwd` 26.11-05, `kirotux-calamares` 3.4.2.r20-4, `kirotux-calamares-config` 26.11-24,
  `kirotux-hyprland-premium` 26.11-32, `kiro-hyprland-caelestia` 26.11-06, `caelestia-shell` 2.5.0, `caelestia-cli`
  1.1.3, `hyprland` 0.57.2, `quickshell` 0.3.2, `nvidia-utils` 620.73.04, `kirotux-wallpapers` 26.11-01,
  `kirotux-sddm-simplicity` 26.11-05, `kiro-system-files` 26.11-22, `archlinux-tweak-tool` 26.11-48.
- **Get it:** [KiroTux Hyprland Caelestia on Ko-fi](https://ko-fi.com/s/90ab737444). Caelestia is made by
  [caelestia-dots](https://github.com/caelestia-dots/shell) (soramane and contributors, GPL-3.0).

### v26.11.09 — November 9, 2026
**Why a new ISO:** the first KiroTux Hyprland Caelestia release: Hyprland with the Caelestia desktop shell, built on
Kiro and tested as one ISO.
- **Hyprland + Caelestia:** the Hyprland tiling compositor with Caelestia as the desktop shell: a bar along the
  left edge, a frame with rounded corners around the screen, an app launcher, a dashboard (calendar, media, system
  load, weather), a notifications sidebar, a settings window and a lock screen. Caelestia is made by soramane and the
  caelestia-dots contributors (GPL-3.0); Kiro ships it as a package.
- **Colours follow the wallpaper:** Caelestia builds a Material You scheme from the wallpaper, and the shell, your GTK
  apps and the terminal recolour with it, while dark or light mode stays as you set it. Variety changes the
  wallpaper (Alt + N), Super + Shift + W picks a random Kiro wallpaper.
- **The Kiro keys:** Super + D opens the launcher, Super + S the dashboard, Super + N the notifications,
  Super + Ctrl + S the full list. Volume, media and brightness keys go through the shell, with an on-screen slider.
- **A calm screen:** the screen turns off after 15 minutes of idle and never locks by itself; it locks before sleep.
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
- **A Wayland installer:** Calamares (Qt6), with ext4 as the default file system and GRUB or systemd-boot.
- **The premium settings app** (Ctrl + Alt + H): look, windows, wallpaper, displays, keyboard, power and more. New
  for this edition: one bar on two screens (hide the bar per screen) and "Match Caelestia's frame", which rounds your
  windows to follow the frame around the screen. Power writes its times into Caelestia, so the two never fight.
- **NVIDIA:** boot line 3 installs the right NVIDIA driver during the install, including PRIME on hybrid laptops.
- **Tested on real hardware:** an Intel desktop, an NVIDIA RTX desktop with two screens and an Intel + AMD laptop,
  plus a QEMU virtual machine: install, suspend and resume, lid, brightness keys.
- **Fresh software:** kernel 7.2.14 (LTS 6.18.60 as backup), Hyprland 0.57.2, Firefox 159 and the November Arch
  updates, with the October AMD microcode.
- **Packages:** `kiro-hyprland-caelestia` 26.11-05, `caelestia-shell` 2.5.0 (on `quickshell` 0.3.2 from Arch),
  `caelestia-cli` 1.1.3, `kirotux-hyprland-premium` 26.11-10, `hyprland` 0.57.2, `kirotux-calamares` 3.4.2.r20-3,
  `kirotux-calamares-config` 26.11-22, `kiro-news` 26.11-11, `kirotux-news` 26.11-05, `kiro-gdrive` 26.10-10,
  `archlinux-tweak-tool` 26.11-26.
- **Get it:** https://ko-fi.com/s/90ab737444
