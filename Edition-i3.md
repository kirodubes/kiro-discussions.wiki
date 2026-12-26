# Edition: i3

**[i3](https://i3wm.org)** is the tiling window manager many people start with: every new window gets its own place
next to the others, so nothing overlaps, and a busy workspace turns into tabs or a stack with one key. KiroTux i3 sets
it up the Kiro way, ready the moment it boots, and gives it its own premium settings app: **230 looks**, each one click
away. It is the twelfth KiroTux edition, the fourth one on an X11 tiling window manager, and another Christmas present
from us to you.

![KiroTux i3: tiled windows and Kiro TWM Tweak Tool Premium on the i3 desktop](images/desktop/i3.webp)

More screenshots in the [Gallery](Gallery#i3).

**[Get KiroTux i3 on Ko-fi](https://ko-fi.com/s/68b8a55411)**

**Watch:** KIROTUX 034 : KiroTux i3: the tiling desktop with 230 looks, each one click away

[![KIROTUX 034 : KiroTux i3: the tiling desktop with 230 looks, each one click away](https://i.ytimg.com/vi/AWYml3wWs94/hqdefault.jpg)](https://youtu.be/AWYml3wWs94)

## What's on the desktop

- **i3 4.25.1** with i3bar at the bottom: workspaces, then i3status with CPU, load, free disk space, volume, the date
  and a 24-hour clock, and the tray
- **Alacritty** as the terminal (Super + Return) and **Thunar** as the file manager (Super + Shift + Return)
- **rofi** to launch apps (Super + D), **Firefox** (Ctrl + Alt + F)
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Logout menu** (Super + X) and the power menu (Super + Shift + X)
- **Notifications** for updates, news and your apps' messages
- **Premium settings app** (Ctrl + Alt + H), see
  [Premium Settings App](Premium-Settings-App#kiro-twm-tweak-tool-premium)

All keys live in one plain text file, `~/.config/i3/config`, so changing a key is a single line.

## Kiro TWM Tweak Tool Premium

One app for all Kiro tiling window managers; on KiroTux i3 it shows the i3 pages.

- **Desktop looks:** 50 ready-made looks for every day. One click sets the theme of your apps, the window colours,
  icons, cursor, wallpaper and terminal colours. On i3 a look colours the bar and the window borders. **Preview**
  shows a look full-size first.
- **Seasons:** 180 more looks for nine occasions through the year, 20 for each, with a reminder before a season ends.
- **Your own looks:** save the look you made, export it and import it on another computer, mix the colours of one
  look with the wallpaper of another, and **Back to my previous look** undoes the last change. **Look from a
  picture** finds a matching look for any picture, and **Day and night** switches between two looks by itself.
- **Theme:** i3's 21 colour themes as pictures, each with Apply and Preview. The same page sets the gap between
  windows and the border width.
- **App theme and Border colours:** theme, icons, cursor, font, light or dark; the border colour of the focused
  window and of the others ("Theme colours" gives the theme's own back).
- **Display, Wallpaper, Mouse & touchpad, Keyboard, Windows, Startup apps, Default apps, App placement, Keys** (every
  key of i3, searchable) and **Update & News**. There is no dock on i3: the Dock page stays greyed out.

## Working with windows

Each new window gets its own place next to the others. Super + H puts the next window beside the one you are in,
Super + Shift + V puts it below. When a workspace gets busy, Super + Z turns it into tabs and Super + S into a stack;
Super + Shift + S takes it back to a split. Super + Shift + Space lets a single window float, Super + Space jumps
between tiled and floating windows, Super + F makes a window full screen, and Super + Q closes it.

Super + J, K, L and ; (or the arrow keys) move the focus left, down, up or right, and Super + Shift with the same keys
moves the window that way. Super + A selects the parent container, so the next split or layout key works on a group
of windows.

Super + 1 to 0 switches between ten workspaces, and Super + Shift + 1 to 0 takes the window along. Super + Tab goes
back to the workspace you came from, Alt + Tab to the next one.

Super + Shift + G changes the gaps live: O for the outer gap, I for the inner one, then + or − (0 removes them,
Escape leaves). Super + B hides or shows the bar. Super + Shift + C reloads the config and Super + Shift + R restarts
i3 in place; your windows stay.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: i3](Keybindings-i3).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper. Thank you to the i3 developers.

- i3: [Website](https://i3wm.org) · [User's Guide](https://i3wm.org/docs/userguide.html) · [GitHub](https://github.com/i3/i3)
- Arch Wiki: [i3](https://wiki.archlinux.org/title/I3)
- Limine: [Website](https://limine-bootloader.org/) · [GitHub](https://github.com/Limine-Bootloader/Limine)

## Releases

Newest first. The same list for every edition: [Release Notes](Release-Notes).

### v27.01.01 — December 26, 2026
**Why a new ISO:** Some laptops with two graphics chips got a black screen instead of a desktop. This ISO fixes that, and the installer shows you what you are getting. Already installed? No need to reinstall: update as usual. This ISO is for new installs.

- **No more black screen on laptops with two graphics chips.** The new X.Org crashes when the second chip has no screen
  connected to it. The system sees that at start-up and avoids it, on the live ISO and after install.
- **A new installer slideshow** with real pictures, and a **Discover** button that shows everything on board, before or
  during the install.
- **Gaming Tweak Tool is on board:** it sets up Steam and the right drivers for your graphics card, with 57 games one click
  away. You don't play? Untick it on the Extras page.
- **A faster live start:** without an NVIDIA card you no longer wait up to 30 seconds.
- **The logout screen with more than one screen:** all screens go dark now, and you choose which one gets the buttons.
- **A new news page:** a picture with every item, and filters for the topics you like.
- **Fresh software:** the newest Linux kernels, the December firmware and the latest Arch updates.

Tested with a live start in a virtual machine. The installer is the same on every edition, and got full installs on other KiroTux editions.

### v26.12.23 — December 24, 2026
**Why a new ISO:** a safer installer. Already installed? No need to reinstall: your apps and the premium app keep
updating as usual. This ISO is for new installs.

- **A crash in the installer is fixed:** it could close by itself on the partition page when you quickly changed the
  swap or the file system.
- **In French and Spanish** the "Go Back" button before the install starts reads right.
- **When memory runs low,** the system no longer closes your whole desktop.
- **A new volume icon** in the bar.
- **Fresh software:** the newest premium app and Linux kernel, and the December Arch updates.
- **Tested** in UEFI and BIOS virtual machines: with and without encryption, with real hibernate and wake-up.
- **Get it:** [KiroTux i3 on Ko-fi](https://ko-fi.com/s/68b8a55411).

### v26.12.17 — December 17, 2026
**Why a new ISO:** the first KiroTux i3, and the fourth KiroTux edition on an X11 tiling window manager: i3 set up the
Kiro way, with its own premium settings app, built on Kiro and tested as one ISO. Another Christmas present.

- **i3, ready to use:** every new window gets its own place, side by side or on top of each other, as tabs or as a
  stack. A bar at the bottom, ten workspaces, Kiro's keys in one file, and Kiro Atelier paintings as wallpapers.
- **The premium settings app** (Ctrl + Alt + H), Kiro TWM Tweak Tool Premium: 230 looks (50 for every day and 180
  seasonal ones), each colouring the bar and the window borders, i3's 21 colour themes as pictures, Look from a
  picture, your own looks, Day and night, and a page for every setting, so you never open a config file.
- **Notifications that show up:** updates, news and your apps' messages.
- **Straight into i3:** after the install you log into Kiro's own i3 session.
- **You choose what gets installed:** the installer's Extras page lists the apps on the ISO in groups, all ticked.
  Untick a group, or press **Customize…** and untick single apps, and the installer leaves them out. Firefox always
  stays. Everything is already on the ISO, so the install needs no internet. See [Installation](Installation).
- **Choose your boot loader:** GRUB, systemd-boot or **Limine**, with ext4, btrfs or xfs, encrypted or not. BIOS
  computers get GRUB.
- **Hibernation:** swap to a partition or a file, encrypted or not, on UEFI and on older BIOS computers.
- **An installer in your language:** every install step is shown in your own language (14 languages), and the
  summary page says whether your disk is encrypted and which kind of swap you get.
- **NVIDIA:** the right driver is picked during the install.
- **Tested on two desktops (Intel, and NVIDIA with three screens) plus UEFI and BIOS virtual machines:** GRUB,
  systemd-boot and Limine; ext4, btrfs and xfs; swap file and partition, with hibernation and wake-up; LUKS2; an install
  in Dutch. Every install logs straight into Kiro's i3, with notifications working and Kiro's system check passing.
- **Fresh software:** kernel 7.3.9 (LTS 6.18.68 as backup), i3 4.25.1, rofi 2.1.2, Firefox 162, Mesa 26.3 and the
  December Arch updates.
- **Get it:** [KiroTux i3 on Ko-fi](https://ko-fi.com/s/68b8a55411).
