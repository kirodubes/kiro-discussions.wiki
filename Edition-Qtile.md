# Edition: Qtile

**[Qtile](https://qtile.org)** is a tiling window manager written and configured in Python: every new window gets its
own part of the screen, so nothing overlaps, and seven layouts decide how your windows share it. KiroTux Qtile sets it
up the Kiro way, ready the moment it boots, and gives it its own premium settings app: **230 looks**, each one click
away. It is the eleventh KiroTux edition, the third one on an X11 tiling window manager, and another Christmas present
from us to you.

![KiroTux Qtile: Kiro TWM Tweak Tool Premium and a volume mixer tiled on the Qtile desktop](images/desktop/qtile.webp)

More screenshots in the [Gallery](Gallery#qtile).

**[Get KiroTux Qtile on Ko-fi](https://ko-fi.com/s/be5994c992)**

**Watch:** KIROTUX 033 : KiroTux Qtile: the tiling desktop with 230 looks, each one click away

[![KIROTUX 033 : KiroTux Qtile: the tiling desktop with 230 looks, each one click away](https://i.ytimg.com/vi/gKHidNpQLcY/hqdefault.jpg)](https://youtu.be/gKHidNpQLcY)

## What's on the desktop

- **Qtile 0.37.1** with its own bar on every screen: workspaces, the layout, the window title, CPU, the kernel,
  memory, free disk space, volume, a 24-hour clock and the tray (on the main screen)
- **Alacritty** as the terminal (Super + Return) and **Thunar** as the file manager (Super + Shift + Return)
- **rofi** to launch apps (Super + D), **Firefox** (Ctrl + Alt + F)
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Plank** as a dock at the bottom that hides itself until you need it
- **Logout menu** (Super + X) and the power menu (Super + Shift + X)
- **Notifications** for updates, news and your apps' messages
- **Premium settings app** (Ctrl + Alt + H), see
  [Premium Settings App](Premium-Settings-App#kiro-twm-tweak-tool-premium)

All keys live in one file, `~/.config/qtile/config.py`, so changing a key is a single line.

## Kiro TWM Tweak Tool Premium

One app for all Kiro tiling window managers; on KiroTux Qtile it shows the Qtile pages.

- **Desktop looks:** 50 ready-made looks for every day. One click sets the theme of your apps, the window colours,
  icons, cursor, wallpaper, terminal colours and, if you like, a dock. On Qtile a look colours the bar and the window
  borders. **Preview** shows a look full-size first.
- **Seasons:** 180 more looks for nine occasions through the year, 20 for each, with a reminder before a season ends.
- **Your own looks:** save the look you made, export it and import it on another computer, mix the colours of one
  look with the wallpaper of another, and **Back to my previous look** undoes the last change. **Look from a
  picture** finds a matching look for any picture, and **Day and night** switches between two looks by itself.
- **Theme:** Qtile's eight colour themes as pictures, each with Apply and Preview, and the look you applied shows
  among them as "Your desktop look". The same page sets the gap between windows and the border width.
- **App theme and Border colours:** theme, icons, cursor, font, light or dark; the border colour of the focused
  window and of the others ("Theme colours" gives the theme's own back).
- **Display, Wallpaper, Mouse & touchpad, Keyboard, Windows, Startup apps, Default apps, App placement, Keys** (every
  key of Qtile, searchable), **Dock** and **Update & News**.

## Working with windows

Each new window gets its own part of the screen. Super + Space switches to the next of the seven layouts: MonadTall
(one big window and a column of small ones, the default), MonadWide, Bsp, Matrix, RatioTile, Max and Floating.
Super + Shift + Space lets a single window float, Super + F makes it full screen, Super + Shift + F maximizes it with
the bar still showing, and Super + Q closes it.

Super + H, J, K and L (or the arrow keys) move the focus left, down, up or right, and Super + Shift + H, J, K and L
move the window that way. Super + Ctrl + H, J, K and L make a window bigger, Super + N gives all windows their normal
size back, and Super + Alt + H, J, K and L flip the layout.

Super + 1 to 0 switches between ten workspaces, and Super + Shift + 1 to 0 takes the window along. Super + Tab and
Alt + Tab go to the next workspace. With two or three screens, Super + Shift + Left or Right moves the window to the
other screen.

Super + Shift + T picks one of Qtile's colour themes, Alt + Shift + R reloads the config and Super + Shift + R
restarts Qtile; your windows stay.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Qtile](Keybindings-Qtile).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper. Thank you to the Qtile developers.

- Qtile: [Website](https://qtile.org) · [Docs](https://docs.qtile.org) · [GitHub](https://github.com/qtile/qtile)
- Arch Wiki: [Qtile](https://wiki.archlinux.org/title/Qtile)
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

### v26.12.24 — December 24, 2026
**Why a new ISO:** workspaces that switch again, and a safer installer.

- **Workspaces switch again:** since an Arch update of December 23, windows stayed on the screen when you went to another
  workspace. On this ISO that is fixed.
- **A crash in the installer is fixed:** it could close by itself on the partition page when you quickly changed the
  swap or the file system.
- **In French and Spanish** the "Go Back" button before the install starts reads right.
- **When memory runs low,** the system no longer closes your whole desktop.
- **Fresh software:** the newest premium app and Linux kernel, and the December Arch updates.
- **Tested** in UEFI and BIOS virtual machines, with and without encryption, and on a real computer with an NVIDIA card
  and three screens, with real hibernate and wake-up.
- **Get it:** [KiroTux Qtile on Ko-fi](https://ko-fi.com/s/be5994c992).

**Already installed?** No need to reinstall. If windows stay on the screen when you switch workspace, run `sudo pacman -Syu python-xcffib-kiro`
in a terminal, answer yes when it asks to replace python-xcffib, then log out and in again.

### v26.12.17 — December 17, 2026
**Why a new ISO:** the first KiroTux Qtile, and the third KiroTux edition on an X11 tiling window manager: Qtile set
up the Kiro way, with its own premium settings app, built on Kiro and tested as one ISO. Another Christmas present.

- **Qtile, ready to use:** every new window gets its own part of the screen, with seven layouts on Super + Space. A
  bar on every screen, Kiro's keys in one file, and Kiro Atelier paintings as wallpapers.
- **The premium settings app** (Ctrl + Alt + H), Kiro TWM Tweak Tool Premium: 230 looks (50 for every day and 180
  seasonal ones), each colouring the bar and the window borders, Qtile's eight colour themes as pictures, Look from a
  picture, your own looks, Day and night, and a page for every setting, so you never open a config file.
- **Seasonal looks complete on the first click:** a look whose painting still has to be downloaded sets the
  wallpaper and the login picture the first time.
- **A dock that stays out of the way:** Plank at the bottom, hidden until you need it.
- **Notifications that show up:** updates, news and your apps' messages.
- **A 24-hour clock** on the bar, in every language.
- **You choose what gets installed:** the installer's Extras page lists the apps on the ISO in groups, all ticked.
  Untick a group, or press **Customize…** and untick single apps, and the installer leaves them out. Firefox always
  stays. Everything is already on the ISO, so the install needs no internet. See [Installation](Installation).
- **Choose your boot loader:** GRUB, systemd-boot or **Limine**, with ext4, btrfs or xfs, encrypted or not. BIOS
  computers get GRUB.
- **Hibernation that just works:** swap to a partition or a file, encrypted or not, on UEFI and on older BIOS
  computers.
- **An installer in your language:** every install step is shown in your own language (14 languages), and the
  summary page says whether your disk is encrypted and which kind of swap you get.
- **NVIDIA:** the right driver is picked during the install.
- **Tested on real hardware:** two desktops (Intel, and NVIDIA with three screens, a bar and the login screen on
  each) plus UEFI and BIOS virtual machines, with every boot loader, ext4 and btrfs, a swap file and a swap
  partition, an encrypted install, installs in Dutch with a Belgian keyboard, and real hibernation and wake-up.
- **Fresh software:** kernel 7.3.9 (LTS 6.18.68 as backup), Qtile 0.37.1, rofi 2.1.2, Firefox 162, Mesa 26.3 and the
  December Arch updates.
- **Get it:** [KiroTux Qtile on Ko-fi](https://ko-fi.com/s/be5994c992).
