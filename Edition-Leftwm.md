# Edition: Leftwm

**[Leftwm](https://leftwm.org)** is a tiling window manager written in Rust, "a tiling window manager for
adventurers": fast, small, and with many layouts built in, so one key turns the same windows into a main window with
a stack, a grid, a centred main window or a single full-size window. KiroTux Leftwm sets it up the Kiro way, ready the
moment it boots, and gives it its own premium settings app: **230 looks**, each one click away. It is the thirteenth
KiroTux edition, the fifth one on an X11 tiling window manager, and another Christmas present from us to you.

![KiroTux Leftwm: Kiro TWM Tweak Tool Premium's Desktop looks next to Thunar and the calculator](images/desktop/leftwm.webp)

More screenshots in the [Gallery](Gallery#leftwm).

**[Get KiroTux Leftwm on Ko-fi](https://ko-fi.com/s/a6422f8387)**

**Watch:** KIROTUX 038 : KiroTux Leftwm premium app tour: one-click themes and a look from any picture

[![KIROTUX 038 : KiroTux Leftwm premium app tour: one-click themes and a look from any picture](https://i.ytimg.com/vi/qbnu8s-RGqo/hqdefault.jpg)](https://youtu.be/qbnu8s-RGqo)

## What's on the desktop

- **Leftwm 0.5.5** with a **polybar** at the top of every screen: the app menu, shortcuts, the nine tags, the date
  and a 24-hour clock, and the tray. A second polybar at the bottom shows the layout you are in, the CPU, the
  updates waiting and the power menu. Super + Y hides or shows the bars.
- **Alacritty** as the terminal (Super + Return) and **Thunar** as the file manager (Super + Shift + Return)
- **rofi** to launch apps (Super + D), the app finder (Alt + F2), **Firefox** (Ctrl + Alt + F)
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Logout menu** (Super + X) and the power menu (Super + Shift + X)
- **Notifications** for updates, news and your apps' messages
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App#on-leftwm)

The window keys live in `~/.config/leftwm/config.ron`, the app keys in `~/.config/leftwm/sxhkd/sxhkdrc`; changing a
key is a single line.

## Kiro TWM Tweak Tool Premium

The premium settings app of KiroTux Leftwm opens with Ctrl + Alt + H.

- **Desktop looks:** 50 ready-made looks for every day. One click sets the theme of your apps, the window colours,
  icons, cursor, wallpaper and terminal colours. On Leftwm a look colours the bars and the window borders.
  **Preview** shows a look full-size first.
- **Seasons:** 180 more looks for nine occasions through the year, 20 for each, with a reminder before a season ends.
- **Your own looks:** save the look you made, export it and import it on another computer, mix the colours of one
  look with the wallpaper of another, and **Back to my previous look** undoes the last change. **Look from a
  picture** finds a matching look for any picture, and **Day and night** switches between two looks by itself.
- **Theme:** 26 Kiro themes and 6 community themes for Leftwm, each with a preview picture. The same page sets the
  gap between windows and the border width; a gap or border change shows at once, and your windows stay.
- **App theme and Border colours:** theme, icons, cursor, font, light or dark; the border colour of the focused
  window and of the others ("Theme colours" gives the theme's own back).
- **Display, Wallpaper, Mouse & touchpad, Keyboard, Windows, Startup apps, Default apps, App placement, Keys** (every
  key of Leftwm, searchable) and **Update & News**. There is no dock on Leftwm: the Dock page stays greyed out.

## Working with windows

Leftwm places every new window for you, following the layout of the tag you are on. Super + Space steps to the next
layout and Super + Shift + Space to the previous one: a main window with a stack beside it or below it, a grid,
Fibonacci, a centred main window, monocle (one window at a time) and more. The bottom bar shows the name of the
layout you are in. Super + F makes a window full screen, and Super + Q closes it.

Super + K and Super + J move the focus to the next or previous window; Super + Shift + K and Super + Shift + J move
the window itself up or down the stack.

Super + 1 to 9 switches between nine tags, and Super + Shift + 1 to 9 sends the window to a tag. Super + Tab and
Alt + Tab go to the next tag. With more than one screen, each screen is a workspace: Super + L and Super + H move to
the next or previous one.

Super + G turns the compositor off or on. Super + Shift + R reloads Leftwm and keeps the wallpaper; Super + Shift + S
reloads the app keys.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Leftwm](Keybindings-Leftwm).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper. Thank you to the Leftwm developers.

- Leftwm: [Website](https://leftwm.org) · [Wiki](https://github.com/leftwm/leftwm/wiki) · [GitHub](https://github.com/leftwm/leftwm)
- Arch Wiki: [Leftwm](https://wiki.archlinux.org/title/LeftWM)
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
- **Get it:** [KiroTux Leftwm on Ko-fi](https://ko-fi.com/s/a6422f8387).

### v26.12.18 — December 18, 2026
**Why a new ISO:** the first KiroTux Leftwm, and the fifth KiroTux edition on an X11 tiling window manager: Leftwm
set up the Kiro way, with its own premium settings app, built on Kiro and tested as one ISO. Another Christmas present.

- **Leftwm, ready to use:** every new window gets its place in the layout you pick, with many layouts one key away.
  A polybar at the top and one at the bottom of every screen, nine tags, Kiro's keys, and Kiro Atelier paintings as
  wallpapers.
- **The premium settings app** (Ctrl + Alt + H), Kiro TWM Tweak Tool Premium: 230 looks (50 for every day and 180
  seasonal ones), each colouring the bars and the window borders, 26 Kiro themes and 6 community themes with a
  preview picture each, Look from a picture, your own looks, Day and night, and a page for every setting, so you
  never open a config file.
- **Notifications that show up:** updates, news and your apps' messages.
- **Straight into Leftwm:** after the install you log into Kiro's own Leftwm session.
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
  systemd-boot and Limine; ext4, btrfs and xfs; hibernation; LUKS2; an install in Dutch. Every install logs straight
  into Kiro's Leftwm.
- **Fresh software:** kernel 7.3.9 (LTS 6.18.68 as backup), Leftwm 0.5.5, polybar 3.7.2, sxhkd 0.6.3, rofi 2.1.2,
  Firefox 162, Mesa 26.3 and the December Arch updates.
- **Get it:** [KiroTux Leftwm on Ko-fi](https://ko-fi.com/s/a6422f8387).
