# Edition: Bspwm

**[Bspwm](https://github.com/baskerville/bspwm)** is a tiling window manager: every new window splits the space of
the window you are in, so your windows sit side by side and nothing overlaps. KiroTux Bspwm sets it up the Kiro way,
ready the moment it boots, and gives it its own premium settings app: **230 looks**, each one click away. It is the
tenth KiroTux edition, the second one on an X11 tiling window manager, and another Christmas present from us to you.

![KiroTux Bspwm: Kiro TWM Tweak Tool Premium and a volume mixer tiled on the Bspwm desktop](images/desktop/bspwm.webp)

More screenshots in the [Gallery](Gallery#bspwm).

**[Get KiroTux Bspwm on Ko-fi](https://ko-fi.com/s/495fed0637)**

**Watch:** KIROTUX 032 : KiroTux Bspwm: the tiling desktop with 230 looks, each one click away

[![KIROTUX 032 : KiroTux Bspwm: the tiling desktop with 230 looks, each one click away](https://i.ytimg.com/vi/5FintfQCnHs/hqdefault.jpg)](https://youtu.be/5FintfQCnHs)

## What's on the desktop

- **Bspwm 0.9.12** with **polybar** on every screen: workspaces, the window title, volume, memory, CPU, the time and
  the tray
- **Alacritty** as the terminal (Super + Return) and **Thunar** as the file manager (Super + Shift + Return)
- **rofi** to launch apps (Super + D), **Firefox** (Ctrl + Alt + F)
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Logout menu** (Super + X) and the power menu (Super + Shift + X)
- **Notifications** at the top right: updates, news and your apps' messages
- **Premium settings app** (Ctrl + Alt + H), see
  [Premium Settings App](Premium-Settings-App#kiro-twm-tweak-tool-premium)

All keys live in one plain file, `~/.config/bspwm/sxhkd/sxhkdrc`, so changing a key is a single line.

## Kiro TWM Tweak Tool Premium

One app for all Kiro tiling window managers; on KiroTux Bspwm it shows the Bspwm pages.

- **Desktop looks:** 50 ready-made looks for every day. One click sets the theme of your apps, the window colours,
  icons, cursor, wallpaper, terminal colours and, if you like, a dock. On Bspwm a look colours the bar and the window
  borders. **Preview** shows a look full-size first.
- **Seasons:** 180 more looks for nine occasions through the year, 20 for each, with a reminder before a season ends.
- **Your own looks:** save the look you made, export it and import it on another computer, mix the colours of one
  look with the wallpaper of another, and **Back to my previous look** undoes the last change. **Look from a
  picture** finds a matching look for any picture, and **Day and night** switches between two looks by itself.
- **App theme, Theme and Border colours:** theme, icons, cursor, font, light or dark; the gap between windows and
  the border width; the border colour of the focused window and of the others ("Theme colours" gives the theme's own
  back).
- **Display, Wallpaper, Mouse & touchpad, Keyboard, Windows, Startup apps, Default apps, App placement, Keys** (every
  key of Bspwm, searchable), **Dock** and **Update & News**.

## Working with windows

Each new window splits the window you are in. Super + Space switches a window between tiled, pseudo-tiled, floating
and full screen, Super + F makes it full screen and Super + Q closes it. Super + H, J, K and L move the focus left,
down, up or right, and Super + Shift + H, J, K and L swap the window that way.

Want the next window somewhere else? Super + Ctrl + U, I, O or P picks the side of the next split, and Super + Ctrl +
1 to 9 its size. Super + A and Super + Shift + A flip the layout, Alt + Space turns it a quarter, and Super + [ and
Super + ] make the gaps smaller or bigger.

Super + 1 to 0 switches between ten workspaces, and Super + Shift + 1 to 0 takes the window along. With two or three
screens, Super + BackSpace moves the focus to the next screen and Super + Shift + an arrow key moves the window there.
Super + Y hides or shows the bar.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Bspwm](Keybindings-Bspwm).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper. Thank you to the Bspwm developers.

- Bspwm: [GitHub](https://github.com/baskerville/bspwm) · sxhkd (the keys):
  [GitHub](https://github.com/baskerville/sxhkd)
- polybar: [GitHub](https://github.com/polybar/polybar) · [Wiki](https://github.com/polybar/polybar/wiki)
- Arch Wiki: [Bspwm](https://wiki.archlinux.org/title/Bspwm)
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
- **Tested** in UEFI and BIOS virtual machines: with and without encryption.
- **Get it:** [KiroTux Bspwm on Ko-fi](https://ko-fi.com/s/495fed0637).

### v26.12.17 — December 17, 2026
**Why a new ISO:** the first KiroTux Bspwm, and the second KiroTux edition on an X11 tiling window manager: Bspwm set
up the Kiro way, with its own premium settings app, built on Kiro and tested as one ISO.

- **Bspwm, ready to use:** every new window gets its own part of the screen. A bar on every screen, Kiro's keys in
  one plain file, and Kiro Atelier paintings as wallpapers.
- **The premium settings app** (Ctrl + Alt + H), Kiro TWM Tweak Tool Premium: 230 looks (50 for every day and 180
  seasonal ones), each colouring the bar and the window borders, Look from a picture, your own looks, Day and night,
  and a page for every setting, so you never open a config file.
- **Notifications that show up:** updates, news and your apps' messages appear at the top right.
- **You choose what gets installed:** the installer's Extras page lists the apps on the ISO in groups, all ticked.
  Untick a group, or press **Customize…** and untick single apps, and the installer leaves them out. Firefox always
  stays. Everything is already on the ISO, so the install needs no internet. See [Installation](Installation).
- **Choose your boot loader:** GRUB, systemd-boot or **Limine**, with ext4, btrfs or xfs, encrypted or not. BIOS
  computers get GRUB.
- **Hibernation that just works:** swap to a partition or a file, encrypted or not, on UEFI and on older BIOS
  computers. One passphrase unlocks the system and its swap.
- **An installer in your language:** every install step is shown in your own language (14 languages), and the
  summary page says whether your disk is encrypted and which kind of swap you get.
- **NVIDIA:** the right driver is picked during the install.
- **Tested on real hardware:** two desktops (Intel, and NVIDIA with three screens, a bar and the login screen on
  each) plus UEFI and BIOS virtual machines, with every boot loader, file system and swap choice, an encrypted
  install in Dutch, and real hibernation and wake-up.
- **Fresh software:** kernel 7.3.9 (LTS 6.18.68 as backup), Bspwm 0.9.12, polybar 3.7.2, Firefox 162, Mesa 26.3 and
  the December Arch updates.
- **Get it:** [KiroTux Bspwm on Ko-fi](https://ko-fi.com/s/495fed0637).
