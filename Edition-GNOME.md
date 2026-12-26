# Edition: GNOME

**[GNOME](https://www.gnome.org/)** is a full desktop: a bar on top, an overview of all your windows on one key, and its own
apps for everyday work. KiroTux GNOME is **GNOME, the way you like it, on Arch**, on Wayland, built on Kiro, with its own premium
settings app: **230 looks**, each one click away, and six desktop layouts.

![KiroTux GNOME: Files, the terminal and the dock](images/desktop/gnome.webp)

More screenshots in the [Gallery](Gallery#gnome).

**[Get KiroTux GNOME on Ko-fi](https://ko-fi.com/s/45fba30fec)**

**Watch:** KIROTUX 064 : Install KiroTux GNOME: offline installer, six desktop layouts, 230 one-click looks (18:28)

[![KIROTUX 064 : Install KiroTux GNOME: offline installer, six desktop layouts, 230 one-click looks](https://i.ytimg.com/vi/ebSqR7eEBW0/hqdefault.jpg)](https://youtu.be/ebSqR7eEBW0)

## Dark and light

Three of the 230 looks in a dark and a light version, each with another desktop layout. More in the [Gallery](Gallery#gnome).

| | |
|---|---|
| ![A dark look: Files and the terminal](images/gallery/207-gnome-dark-files-terminal.jpg) | ![A light look: Files and the terminal](images/gallery/208-gnome-light-files-terminal.jpg) |
| ![A dark look with a taskbar: Text Editor and the image viewer](images/gallery/209-gnome-dark-taskbar.jpg) | ![A light look with a taskbar: Text Editor and the image viewer](images/gallery/210-gnome-light-taskbar.jpg) |
| ![A dark look with the dock on the left: Files and Calculator](images/gallery/211-gnome-dark-dock-left.jpg) | ![A light look with the dock on the left: Files and Calculator](images/gallery/212-gnome-light-dock-left.jpg) |

## What's on the desktop

- **GNOME with its own apps:** Files, Text Editor, Papers, Calendar, Clocks, Weather, Maps, Music, Calculator, System Monitor and more
- **A dock and tray icons** from the first login, and Kiro's own look
- **Tweaks and Extension Manager**, for everything GNOME's own Settings leaves out
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous); Kiro Atelier paintings come with it
- **Logout menu** (Super + X)
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App#kirotux-gnome-premium)

## No screen lock

GNOME can only lock the screen when its own login screen, GDM, runs. KiroTux uses SDDM on every edition, so KiroTux GNOME has no
screen lock. The screen still goes dark by itself after 15 minutes.

## KiroTux GNOME Premium

- **Themes:** 50 ready-made looks for every day, each a whole look in one click, and **Look from a picture**, which
  builds a matching look around any picture. Mix looks, save your own, and go back to your previous look.
- **Seasons:** 180 more looks for nine occasions through the year, each on its own painting.
- **Layouts:** a dock below, on the left or on the right, a taskbar with a start menu, only the top bar, or pure GNOME, and one
  click back to the layout you had. Also **Focus mode**: only the top bar, no dock and no notifications, for an hour or until
  you switch it off.
- **Extensions:** a switch for every GNOME extension on your computer. The app tells you when one doesn't fit your version of GNOME.
- **Look:** theme, icons, cursor, font and GNOME's accent colour one by one, and a light look by day and a dark one by night.
- **Windows:** title bar buttons, animations and workspaces.
- **Wallpaper:** Kiro Atelier paintings, KiroTux and Kiro wallpapers or Variety.
- **Keys** (every GNOME shortcut, searchable), **Keyboard**, **Mouse & touchpad**, **GNOME settings**, **Update & News** and
  **Status**, in 14 languages.

A look downloads what it needs the first time you pick it, so that needs internet.

## Working with windows

Super opens the overview, Super + Left / Right tiles a window to a side, Super + Q closes it. Super + Return opens a terminal,
Super + Shift + Return Files, and Alt + F2 runs a command.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: GNOME](Keybindings-GNOME).

## Install less

On the installer's **Extras** page the apps sit in groups, all ticked. Untick **GNOME apps**, or press **Customize…** and untick
single ones, and the installer leaves them out.

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper.

- [GNOME](https://www.gnome.org/) and [GNOME Help](https://help.gnome.org/)
- [Dash to Dock](https://github.com/micheleg/dash-to-dock), [Dash to Panel](https://github.com/home-sweet-gnome/dash-to-panel) and
  [AppIndicator](https://github.com/ubuntu/gnome-shell-extension-appindicator)
- Arch Wiki: [GNOME](https://wiki.archlinux.org/title/GNOME)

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

### v26.12.25 — December 25, 2026
The first KiroTux GNOME release, the twenty-first KiroTux edition.

- **GNOME, the way you like it, on Arch:** GNOME 51 on Wayland with its own apps, on its own 6.8 GB ISO, UEFI and BIOS.
- **KiroTux GNOME Premium** (Ctrl + Alt + H): 230 looks, Look from a picture, six desktop layouts, a switch for every extension,
  Focus mode, wallpaper and every GNOME shortcut, in 14 languages.
- **The installer:** GRUB, systemd-boot or Limine; ext4, btrfs or xfs, encrypted or not. The **Extras** page lets you untick
  GNOME's apps or single apps; no internet needed.
- **Tested** on desktops with NVIDIA graphics (three screens) and Intel graphics, on a laptop with Intel and NVIDIA graphics, and
  in virtual machines, with real suspend and hibernate.
- **Get it:** [KiroTux GNOME on Ko-fi](https://ko-fi.com/s/45fba30fec).
