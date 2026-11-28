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

**Watch:** KIRO 206: KiroTux Hyprland Impasto is here: glassy desktop, widgets, wallpaper colours (2:47)

[![KIRO 206: KiroTux Hyprland Impasto is here](https://i.ytimg.com/vi/Mqlz8QkReho/hqdefault.jpg)](https://www.youtube.com/watch?v=Mqlz8QkReho)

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
