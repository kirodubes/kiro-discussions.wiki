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
