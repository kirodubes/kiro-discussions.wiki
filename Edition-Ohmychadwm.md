# Edition: Ohmychadwm

**Ohmychadwm** is Kiro's own tiling desktop. It is built on [chadwm](https://github.com/siduck/chadwm), which is
built on [dwm](https://dwm.suckless.org): small, fast and driven by the keyboard, with twelve layouts, ten tags and
one bar at the top of every screen. KiroTux Ohmychadwm puts it on its own ISO, ready the moment it boots, and gives
it its own premium settings app: **230 looks**, each one click away, and 18 Ohmychadwm themes, each with its own
painting. It is the fourteenth KiroTux edition, the sixth one on an X11 tiling window manager, and another Christmas
present from us to you.

![KiroTux Ohmychadwm: Kiro TWM Tweak Tool Premium's Desktop looks as the centred main window, the seasonal look names in a terminal and the calculator](images/desktop/ohmychadwm.webp)

More screenshots in the [Gallery](Gallery#ohmychadwm).

**[Get KiroTux Ohmychadwm on Ko-fi](https://ko-fi.com/s/cdd60dc23c)**

**Watch:** KIROTUX 039 : KiroTux Ohmychadwm: Kiro's own tiling desktop with 230 looks, each one click away

[![KIROTUX 039 : KiroTux Ohmychadwm: Kiro's own tiling desktop with 230 looks, each one click away](https://i.ytimg.com/vi/F1seNC9tF9w/hqdefault.jpg)](https://youtu.be/F1seNC9tF9w)

## What's on the desktop

- **Ohmychadwm 26.12** with one **bar** at the top of every screen: the ten tags, the layout you are in, the title of
  the focused window, system information (slstatus), the clock and the tray. Super + B hides or shows the bar.
- **Alacritty** as the terminal (Super + Return) and **Thunar** as the file manager (Super + Shift + Return)
- **rofi** to launch apps (Super + D), the app finder (Alt + F2), **Firefox** (Ctrl + Alt + F)
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Logout menu** (Super + X), the power menu (Super + Shift + X) and the Ohmychadwm system menu (Super + Escape);
  a right-click on the desktop opens the Ohmychadwm menu
- **Notifications** for updates, news and your apps' messages
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App#on-ohmychadwm)

The live session boots straight into Ohmychadwm, and after the install you log straight into it. The app keys live
in `~/.config/ohmychadwm/sxhkd/sxhkdrc`, the window keys in `~/.config/ohmychadwm/chadwm/config.def.h`.

## Kiro TWM Tweak Tool Premium

The premium settings app of KiroTux Ohmychadwm opens with Ctrl + Alt + H.

- **Desktop looks:** 50 ready-made looks for every day. One click sets the theme of your apps, the window colours,
  icons, cursor, wallpaper and terminal colours. On Ohmychadwm a look colours the bar and the window borders.
  **Preview** shows a look full-size first.
- **Seasons:** 180 more looks for nine occasions through the year, 20 for each, with a reminder before a season ends.
- **Your own looks:** save the look you made, export it and import it on another computer, mix the colours of one
  look with the wallpaper of another, and **Back to my previous look** undoes the last change. **Look from a
  picture** finds a matching look for any picture.
- **Themes:** 18 Ohmychadwm themes, each with its own painting. One click sets the wallpaper, the bar colours, the
  window border, the app theme, icons and cursor; Ohmychadwm is rebuilt and restarted for you.
- **Bar & windows:** the border width, the gaps, smart gaps, the bar at the top or the bottom, the tray, and hiding
  the bar after a set time. "Use the theme's values" gives the theme's own back.
- **App theme, Displays, Wallpaper, Mouse & touchpad, Keyboard, Startup apps, Default apps, App placement, Keys**
  (every key of Ohmychadwm, searchable) and **Update & News**. There is no dock on Ohmychadwm, where it would get in
  the way: the Dock page stays greyed out.

## Working with windows

Ohmychadwm places every new window for you, following the layout of the tag you are on. It has twelve layouts:
tile, dwindle, spiral, deck, two kinds of bottom stack, four grids, a centred main window and a centred floating
one. Super + Ctrl + M steps to the next layout, Super + Ctrl + P to the previous one, and Super + Ctrl + F1 to F12
picks one directly. The bar shows the layout you are in. Super + F makes a window full screen, and Super + Q
closes it.

Super + H and Super + L make the main area smaller or bigger; Super + I and Super + N put more or fewer windows in
it. Super + Shift + J and Super + Shift + K move a window down or up the stack. Super + Ctrl + T turns the gaps
between windows off or on. Hold Super and drag with the left mouse button to move a window; Super + the middle mouse
button makes it float.

Super + 1 to 9 switches between the tags, Super + 0 shows them all, and Super + Tab goes back to the tag you were
on. Super + Shift + 1 to 9 sends the window to a tag. With more than one screen, Super + comma and Super + period
move the focus to the previous or next screen.

Super + Shift + R restarts Ohmychadwm, Super + Ctrl + Shift + R rebuilds it after you changed
`config.def.h`, and Super + Shift + S reloads the app keys.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Ohmychadwm](Keybindings-Ohmychadwm).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper. Thank you to the dwm and chadwm
developers.

- Ohmychadwm: [Kiro's page](https://kiroproject.be/ohmychadwm.html) · [GitHub](https://github.com/kirodubes/ohmychadwm)
- chadwm: [GitHub](https://github.com/siduck/chadwm)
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

### v26.12.23 — December 23, 2026
**Why a new ISO:** a safer installer. Already installed? No need to reinstall: your apps and the premium app keep
updating as usual. This ISO is for new installs.

- **The installer no longer closes by itself** on the partition page when you quickly change the swap or the file
  system.
- **In French and Spanish** the "Go Back" button before the install starts reads right.
- **When memory runs low,** the system no longer closes your whole desktop.
- **A new volume icon** in the bar.
- **Fresh software:** the newest premium app and Linux kernel, and the December Arch updates.
- **Tested** in UEFI and BIOS virtual machines: with and without encryption, with real hibernate and wake-up.
- **Get it:** [KiroTux Ohmychadwm on Ko-fi](https://ko-fi.com/s/cdd60dc23c).

### v26.12.18 — December 18, 2026
**Why a new ISO:** the first KiroTux Ohmychadwm, and the sixth KiroTux edition on an X11 tiling window manager:
Kiro's own tiling desktop on its own ISO, with its own premium settings app, built on Kiro and tested as one ISO.
Another Christmas present.

- **Ohmychadwm, ready to use:** every new window gets its place in the layout you pick, with twelve layouts one key
  away. One bar at the top of every screen, ten tags, Kiro's keys, and Kiro Atelier paintings as wallpapers.
- **The premium settings app** (Ctrl + Alt + H), Kiro TWM Tweak Tool Premium: 230 looks (50 for every day and 180
  seasonal ones), each colouring the bar and the window borders, 18 Ohmychadwm themes with a painting each, Look
  from a picture, your own looks, and a page for every setting, so you never open a config file.
- **A lean ISO:** 5.3 GB with Ohmychadwm only, 1.5 GB smaller than the Kiro ISO.
- **Notifications that show up:** updates, news and your apps' messages.
- **Straight into Ohmychadwm:** the live session boots into it, and after the install you log straight into it. In
  a virtual machine the settings app opens once on Displays at the first login, so you can set the screen size.
- **You choose what gets installed:** the installer's Extras page lists the apps on the ISO in nine groups, all
  ticked. Untick a group, or press **Customize…** and untick single apps, and the installer leaves them out. Firefox
  always stays. Everything is already on the ISO, so the install needs no internet. See [Installation](Installation).
- **Choose your boot loader:** GRUB, systemd-boot or **Limine**, with ext4, btrfs or xfs, encrypted or not. BIOS
  computers get GRUB.
- **Hibernation:** swap to a partition or a file, encrypted or not, on UEFI and on older BIOS computers.
- **An installer in your language:** every install step is shown in your own language (14 languages).
- **Tested on two desktops (Intel, and NVIDIA with three screens) plus UEFI and BIOS virtual machines:** GRUB,
  systemd-boot and Limine; ext4, btrfs and xfs; hibernation; LUKS2; an install in Dutch.
- **Fresh software:** kernel 7.3.9 (LTS 6.18.68 as backup), Ohmychadwm 26.12, rofi 2.1.2, Firefox 162 and the
  December Arch updates.
- **Get it:** [KiroTux Ohmychadwm on Ko-fi](https://ko-fi.com/s/cdd60dc23c).
