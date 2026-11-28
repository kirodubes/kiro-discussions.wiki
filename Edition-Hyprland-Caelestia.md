# Edition: Hyprland Caelestia

**[Hyprland](https://github.com/hyprwm/Hyprland)** is a tiling Wayland compositor with smooth animations.
**[Caelestia](https://github.com/caelestia-dots/shell)** is the desktop shell on top of it: the bar, app launcher,
dashboard, notifications, lock screen, wallpaper and a colour scheme taken from the wallpaper. Hyprland only places
the windows; everything else on screen is Caelestia.

![KiroTux Hyprland Caelestia desktop with the app launcher open on the Kiro valley](images/desktop/hyprland-caelestia.webp)

More screenshots, dark and light, in the [Gallery](Gallery#hyprland-caelestia).

**[Get KiroTux Hyprland Caelestia on Ko-fi](https://ko-fi.com/s/90ab737444)**

**Watch:** KIRO 215: KiroTux Hyprland Caelestia: install and first look at the new Quickshell desktop (11:56)

[![KIRO 215: KiroTux Hyprland Caelestia: install and first look at the new Quickshell desktop](https://i.ytimg.com/vi/G1-YtF359Nw/hqdefault.jpg)](https://www.youtube.com/watch?v=G1-YtF359Nw)

**Watch:** KIRO 216: KiroTux Hyprland Caelestia hands-on: dashboard, wallpapers, premium app on two screens (21:43)

[![KIRO 216: KiroTux Hyprland Caelestia hands-on](https://i.ytimg.com/vi/63DIJX_kUAY/hqdefault.jpg)](https://www.youtube.com/watch?v=63DIJX_kUAY)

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
