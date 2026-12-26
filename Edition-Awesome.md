# Edition: awesome

**[awesome](https://awesomewm.org/)** is a tiling window manager: it puts your windows side by side for you, so
nothing overlaps and you never hunt for a window. KiroTux awesome sets it up the Kiro way, ready the moment it
boots, and gives it its own premium settings app: **230 looks**, each one click away. It is the ninth KiroTux
edition, the first one on an X11 tiling window manager, and another Christmas present from us to you.

![KiroTux awesome: Kiro TWM Tweak Tool Premium over the awesome desktop](images/desktop/awesome.webp)

More screenshots in the [Gallery](Gallery#awesome).

**[Get KiroTux awesome on Ko-fi](https://ko-fi.com/s/55d455f9ea)**

**Watch:** KIROTUX 029: KIRO 029 : KiroTux awesome: the tiling desktop with 230 looks, each one click away (1:42)

[![KIROTUX 029: KIRO 029 : KiroTux awesome: the tiling desktop with 230 looks, each one click away](https://i.ytimg.com/vi/5nJesHx9jRE/hqdefault.jpg)](https://www.youtube.com/watch?v=5nJesHx9jRE)

## What's on the desktop

- **awesome 4.3** with a top and a bottom bar, workspaces (tags) 1 to 9, a window list and a menu
- **Alacritty** as the terminal (Super + Return) and **Thunar** as the file manager (Super + Shift + Return)
- **rofi** to launch apps (Super + D), **Firefox** (Ctrl + Alt + F)
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Logout menu** (Super + X) and the power menu (Super + Shift + X)
- **Premium settings app** (Ctrl + Alt + H), see
  [Premium Settings App](Premium-Settings-App#kiro-twm-tweak-tool-premium)

## Kiro TWM Tweak Tool Premium

One app for all Kiro tiling window managers; on KiroTux awesome it shows the awesome pages.

- **Looks:** 50 ready-made looks for every day. One click sets the theme of your apps, the window colours, icons,
  cursor, wallpaper, terminal colours and, if you like, a dock. On awesome a look colours both bars, the workspace
  numbers, the window list, the menus and the window borders. **Preview** shows a look full-size first.
- **Seasons:** 180 more looks for nine occasions through the year, 20 for each, with a reminder before a season ends.
- **Your own looks:** save the look you made, export it and import it on another computer, mix the colours of one
  look with the wallpaper of another, and **Back to my previous look** undoes the last change. **Look from a
  picture** finds a matching look for any picture, and **Day and night** switches between two looks by itself.
- **Look, Theme and Border colours:** theme, icons, cursor, font, light or dark; awesome's own themes with a picture
  of each; the border colour of the focused window and of the others ("Theme colours" gives the theme's own back).
- **Display, Wallpaper, Mouse & touchpad, Keyboard, Windows, Startup apps, Default apps, App placement, Keys** (every
  key of awesome, searchable), **Dock** and **Update & News**.

## Working with windows

New windows tile on their own. Super + Space switches the layout (tiled, floating, maximized and more), Super + F
makes a window full screen and Super + Shift + Space lets it float. Super + Q closes a window. Super + H, J, K and L
move the focus, Super + Shift + J and K swap windows, and Super + Ctrl + Return makes a window the master.

Super + 1 to 9 switches workspaces, Super + Shift + 1 to 9 takes the window along, and Super + Tab or Super + arrow
keys go to the next or previous one. With two or three screens, Super + Ctrl + J and K move the focus between them.

Press **Super + Ctrl + S** for the searchable list of all keys, or **Super + S** for awesome's own overview. All keys
are on [Keybindings: awesome](Keybindings-Awesome).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper. Thank you to the awesome developers.

- awesome: [Website](https://awesomewm.org/) · [Documentation](https://awesomewm.org/doc/api/) ·
  [GitHub](https://github.com/awesomeWM/awesome)
- Arch Wiki: [awesome](https://wiki.archlinux.org/title/Awesome)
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

Tested with a full install in a virtual machine, and live on a laptop with two graphics chips.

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
- **Get it:** [KiroTux awesome on Ko-fi](https://ko-fi.com/s/55d455f9ea).

### v26.12.16 — December 16, 2026
**Why a new ISO:** the first KiroTux awesome, and the first KiroTux edition on an X11 tiling window manager: awesome
set up the Kiro way, with its own premium settings app, built on Kiro and tested as one ISO.

- **The premium settings app** (Ctrl + Alt + H), Kiro TWM Tweak Tool Premium: 230 looks (50 for every day and 180
  seasonal ones), each colouring the whole awesome desktop, Look from a picture, your own looks, Day and night, and a
  page for every setting, so you never open a config file.
- **You choose what gets installed:** the installer's Extras page lists the apps on the ISO in groups (media, editors,
  printing, backups, firewall, power tuning and more), all ticked. Untick a group, or press **Customize…** and untick
  single apps, and the installer leaves them out. Firefox always stays. Everything is already on the ISO, so the
  install needs no internet. See [Installation](Installation).
- **Choose your boot loader:** GRUB, systemd-boot or **Limine**, with ext4, btrfs or xfs, encrypted or not. BIOS
  computers get GRUB.
- **Hibernation that just works:** swap to a partition or a file, encrypted or not, on UEFI and on older BIOS
  computers. One passphrase unlocks the system and its swap, and "Swap (no Hibernate)" really means no hibernation.
- **An installer in your language:** every install step is shown in your own language (14 languages), and the
  summary page says whether your disk is encrypted and which kind of swap you get. Your boot menu says KiroTux.
- **NVIDIA:** the right driver for your card, also on laptops with two graphics chips; older cards get nouveau.
- **Tested on real hardware:** two desktops (one NVIDIA with three screens) and three laptops (one NVIDIA, one old
  BIOS laptop), plus UEFI and BIOS virtual machines, with every boot loader, file system and swap choice, and real
  hibernation and wake-up.
- **Fresh software:** kernel 7.3.8 (LTS 6.18.68 as backup), awesome 4.3, Firefox 162, Mesa 26.3 and the December Arch
  updates.
- **Get it:** [KiroTux awesome on Ko-fi](https://ko-fi.com/s/55d455f9ea).
