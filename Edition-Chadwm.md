# Edition: Chadwm

**[Chadwm](https://github.com/siduck/chadwm)** is [dwm](https://dwm.suckless.org) with a modern bar: a tiling window
manager written in C and compiled for your settings, small, fast and driven by the keyboard. Every new window gets
its own place next to the others, so nothing overlaps, with 13 layouts, ten tags and a bar on every screen. KiroTux
Chadwm sets it up the Kiro way, ready the moment it boots, and gives it its own premium settings app: **230 looks**,
each one click away. It is the fifteenth KiroTux edition, the seventh one on an X11 tiling window manager, and
another Christmas present from us to you.

![KiroTux Chadwm: Kiro TWM Tweak Tool Premium's Desktop looks in the centre, the seasonal look names in a terminal and the calculator](images/desktop/chadwm.webp)

More screenshots in the [Gallery](Gallery#chadwm).

**[Get KiroTux Chadwm on Ko-fi](https://ko-fi.com/s/47cf8ce2e9)**

**Watch:** KIROTUX 042 : KiroTux Chadwm: dwm with a modern bar and 230 looks, each one click away

[![KIROTUX 042 : KiroTux Chadwm: dwm with a modern bar and 230 looks, each one click away](https://i.ytimg.com/vi/zYAXKLIv71I/hqdefault.jpg)](https://youtu.be/zYAXKLIv71I)

## What's on the desktop

- **Chadwm** with a **bar** at the top of every screen: the ten tags, the layout you are in, the updates waiting,
  the CPU, the memory, the date and clock, and the tray. Super + B hides or shows the bar.
- **Alacritty** as the terminal (Super + Return) and **Thunar** as the file manager (Super + Shift + Return)
- **rofi** to launch apps (Super + D), the app finder (Alt + F2), **Firefox** (Ctrl + Alt + F)
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Logout menu** (Super + X) and the power menu (Super + Shift + X)
- **Notifications** for updates, news and your apps' messages
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App#on-chadwm)

After the install you log straight into Kiro's own Chadwm session. The app keys live in
`~/.config/chadwm/sxhkd/sxhkdrc`, the window keys in `~/.config/chadwm/chadwm/config.def.h`.

## Kiro TWM Tweak Tool Premium

The premium settings app of KiroTux Chadwm opens with Ctrl + Alt + H.

- **Desktop looks:** 50 ready-made looks for every day. One click sets the theme of your apps, the window colours,
  icons, cursor, wallpaper and terminal colours. On Chadwm a look colours the bar and the window borders and
  rebuilds Chadwm for you, with one password prompt; the look's painting stays your wallpaper. **Preview** shows a
  look full-size first.
- **Seasons:** 180 more looks for nine occasions through the year, 20 for each, with a reminder before a season ends.
- **Your own looks:** save the look you made, export it and import it on another computer, mix the colours of one
  look with the wallpaper of another, and **Back to my previous look** undoes the last change. **Look from a
  picture** finds a matching look for any picture.
- **Theme:** Chadwm's nine colour themes for the windows and the bar, plus the gap between windows and the border
  width. Chadwm is rebuilt and restarts for you.
- **App theme and Border colours:** theme, icons, cursor, font, light or dark; the border colour of the focused
  window and of the others ("Theme colours" gives the theme's own back).
- **Display, Wallpaper, Mouse & touchpad, Keyboard, Windows, Startup apps, Default apps, App placement, Keys** (every
  key of Chadwm, searchable) and **Update & News**. There is no dock on Chadwm, where it would get in the way: the
  Dock page stays greyed out.

## Working with windows

Chadwm places every new window for you, following the layout of the tag you are on. It has 13 layouts: tile,
monocle (one full window), spiral, dwindle, deck, two kinds of bottom stack, four grids, a centred main window and a
centred floating one. Super + Ctrl + M steps to the next layout and Super + Ctrl + P to the previous one; Super +
Ctrl + F1 to F6 pick tile, spiral, bottom stack, horizontal bottom stack, grid and the centred main window directly.
The bar shows the layout you are in. Super + F makes a window full screen, and Super + Q closes it.

Super + J and Super + K move the focus to the next or previous window; Super + Shift + J and Super + Shift + K move
the window itself down or up the stack. Super + H and Super + L make the main area smaller or bigger, and Super + N
puts one window less in it. Super + Shift + Space makes a window float, and Super + Ctrl + T turns the gaps between
windows off or on.

Super + 1 to 9 switches between the tags (the AZERTY keys work too), Super + 0 shows them all, and Super + Tab goes
back to the tag you were on. With more than one screen, Super + comma and Super + semicolon move the focus to the
previous or next screen.

Super + G turns the compositor off or on. Super + Shift + R restarts Chadwm, and Super + Shift + S reloads the app
keys.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Chadwm](Keybindings-Chadwm).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper. Thank you to the dwm and chadwm
developers.

- Chadwm: [GitHub](https://github.com/siduck/chadwm)
- dwm: [Website](https://dwm.suckless.org) · [Arch Wiki](https://wiki.archlinux.org/title/Dwm)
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
- **Get it:** [KiroTux Chadwm on Ko-fi](https://ko-fi.com/s/47cf8ce2e9).

### v26.12.18 — December 18, 2026
**Why a new ISO:** the first KiroTux Chadwm, and the seventh KiroTux edition on an X11 tiling window manager: Chadwm
set up the Kiro way, with its own premium settings app, built on Kiro and tested as one ISO. Another Christmas present.

- **Chadwm, ready to use:** dwm with a modern bar, written in C and compiled for your settings. Every new window gets
  its own place next to the others, so nothing overlaps, with 13 layouts stepped through with Super + Ctrl + M and
  Super + Ctrl + P. Ten tags, Super + 1 to 9 to switch (AZERTY keys too) and Super + 0 to see them all. On every
  screen a bar with the tags, the layout, the updates, CPU, memory, date and clock, and the tray. Kiro's keys, and
  Kiro Atelier paintings as wallpapers with Variety.
- **The premium settings app** (Ctrl + Alt + H), Kiro TWM Tweak Tool Premium: 230 looks (50 for every day and 180
  seasonal ones). On Chadwm a look colours the bar and the window borders and rebuilds Chadwm for you, with one
  password prompt; the Theme page has Chadwm's nine colour themes, plus gaps and border width. Look from a picture,
  your own looks, and a page for every setting, so you never open a config file.
- **A look stays put:** the look's painting stays your wallpaper, its colours show at once without logging out, and
  the tray icons come back by themselves.
- **Updates reach you:** a Chadwm update from Kiro is the Chadwm you run, until you change a setting and Chadwm is
  rebuilt for you.
- **No dock on Chadwm:** the Dock page is greyed out, with a note why.
- **Notifications that show up:** updates, news and your apps' messages.
- **Straight into Chadwm:** after the install you log into Kiro's own Chadwm session.
- **You choose what gets installed:** the installer's Extras page lists the apps on the ISO in nine groups, all
  ticked. Untick a group, or press **Customize…** and untick single apps, and the installer leaves them out. Firefox
  always stays. Everything is already on the ISO, so the install needs no internet. The install slideshow only
  mentions the firewall and Timeshift when you keep them. See [Installation](Installation).
- **Choose your boot loader:** GRUB, systemd-boot or **Limine**, with ext4, btrfs or xfs, encrypted or not. BIOS
  computers get GRUB.
- **Hibernation:** swap to a partition or a file, encrypted or not, on UEFI and on older BIOS computers; one
  passphrase unlocks the system and its swap.
- **An installer in your language:** every install step is shown in your own language (14 languages), and the
  summary page says whether your disk is encrypted and which kind of swap you get.
- **NVIDIA:** the right driver is picked during the install.
- **Tested on two desktops (Intel, and NVIDIA with three screens) plus UEFI and BIOS virtual machines:** GRUB,
  systemd-boot and Limine; ext4, btrfs and xfs; swap file and partition, with hibernation and wake-up; LUKS2 with
  GRUB and Limine; installs in Dutch, German and French. Every install logs straight into Kiro's Chadwm.
- **Fresh software:** kernel 7.3.9 (LTS 6.18.68 as backup), sxhkd 0.6.3, rofi 2.1.2, Variety 0.9.2, Firefox 162,
  Mesa 26.3 and the December Arch updates.
- **Get it:** [KiroTux Chadwm on Ko-fi](https://ko-fi.com/s/47cf8ce2e9).
