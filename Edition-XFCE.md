# Edition: XFCE

**[XFCE](https://xfce.org/)** is a classic desktop: a panel, a menu, windows you move and resize yourself, and
everything where you expect it. KiroTux XFCE makes it spectacular with its own premium settings app: **230 themes**,
each a whole look in one click. It is the first KiroTux edition on X11, and our Christmas present to you.

![KiroTux XFCE: the Themes page of KiroTux XFCE Premium on the Kiro Atelier desktop](images/desktop/xfce.webp)

More screenshots in the [Gallery](Gallery#xfce).

**[Get KiroTux XFCE on Ko-fi](https://ko-fi.com/s/fa65c1dbc5)**

**Watch:** KIROTUX 027: KiroTux XFCE released: new ISO, Limine, make Kiro lean in Calamares (1:34)

[![KIROTUX 027: KiroTux XFCE released](https://i.ytimg.com/vi/Gth11488m1s/hqdefault.jpg)](https://www.youtube.com/watch?v=Gth11488m1s)

## What's on the desktop

- **XFCE 4.20** with the Kiro panel, the Whisker menu (Alt + F1) and the app finder (Alt + F3)
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Thunar** as the file manager (Super + Shift + Return)
- **Logout menu** (Super + X) and the lock screen (Ctrl + Alt + R)
- **Screenshots** with Print (whole screen) and Ctrl + Print (choose)
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App#kirotux-xfce-premium)

## KiroTux XFCE Premium

- **Themes:** 50 ready-made looks for every day. One click sets the theme, window borders, icons, cursor, font,
  wallpaper, panel, dock, terminal colours and the login screen. **Preview** shows the whole desktop first,
  **Surprise me** picks one for you, and **Look from a picture** builds a matching look around any picture.
  Save your own looks, export and import them, and go back to your previous look.
- **Seasons:** 180 more looks for nine occasions through the year, from winter and Valentine to Halloween and
  Christmas, each on its own painting.
- **Panel & dock:** eight panel layouts, a dock with 200 themes on any screen edge, and **Focus mode**: a small bar,
  no dock and no notifications for an hour, and everything comes back as it was.
- **Look, Windows, Wallpaper, Keyboard, Mouse & touchpad, Keys, XFCE settings and Update & News**, in 13 languages.

## Working with windows

Windows open where XFCE places them; drag them by the title bar, or Alt + F7 (move) and Alt + F8 (resize) with
the arrow keys. Shift + Super + Q closes a window, Alt + F10 maximizes it and Alt + F11 goes fullscreen.
Alt + Tab and Super + Tab switch between windows.

Ctrl + F1 to F12 switches workspaces, Ctrl + Alt + arrow keys move between them, and Ctrl + Shift + Alt + arrow
keys take the window along.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: XFCE](Keybindings-XFCE).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper.

- XFCE: [Website](https://xfce.org/) · [Documentation](https://docs.xfce.org/) ·
  [GitLab](https://gitlab.xfce.org/xfce)
- Arch Wiki: [Xfce](https://wiki.archlinux.org/title/Xfce)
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
- **The screen stays on** while you install, also when you don't touch the mouse.
- **A faster live start:** without an NVIDIA card you no longer wait up to 30 seconds.
- **The logout screen with more than one screen:** all screens go dark now, and you choose which one gets the buttons.
- **A new news page:** a picture with every item, and filters for the topics you like.
- **Fresh software:** the newest Linux kernels, the December firmware and the latest Arch updates.

Tested with a full install in a virtual machine, encrypted, with restarts.

### v26.12.23 — December 23, 2026
**Why a new ISO:** a safer installer, and your desktop has sounds now. Already installed? No need to reinstall: your apps and the premium
app keep updating as usual. This ISO is for new installs.

- **The installer no longer closes by itself** on the partition page when you quickly change the swap or the file
  system.
- **Sounds:** a sound when you log in, when you change the volume and with some notifications. Turn them off in
  Settings > Appearance > "Enable event sounds".
- **"Log in automatically"** now starts the KiroTux session, just like a normal login.
- **In French and Spanish** the "Go Back" button before the install starts reads right.
- **When memory runs low,** the system no longer closes your whole desktop.
- **The newest premium app:** the dock's icons can zoom, and seasonal looks bring their painting the first time.
- **Fresh software:** the newest Linux kernel and the December Arch updates.
- **Tested** on a desktop with Intel graphics and in virtual machines: with and without encryption, with every boot
  loader and file system, and with real hibernate and wake-up.
- **Get it:** [KiroTux XFCE on Ko-fi](https://ko-fi.com/s/fa65c1dbc5).

### v26.12.16 — December 16, 2026
**Why a new ISO:** a better installer. Already installed? No need to reinstall: your apps and the premium app keep
updating as usual. This ISO is for new installs.

- **Hibernation that just works:** swap to a file now hibernates and wakes up again, on older BIOS computers and on
  UEFI, encrypted or not. "Swap (no Hibernate)" really means no hibernation now.
- **Encryption:** unlocking with GRUB is fast, and encrypted partitions are lined up for modern 4K disks.
- **Reinstalling:** a second install on a disk that already had btrfs works, and Limine keeps one clean boot entry.
- **In your language:** every install step is shown in your own language (14 languages), and the summary page says
  whether your disk is encrypted and which kind of swap you get.
- **Small fixes:** the user names liveuser and builduser can't be chosen anymore, no more warnings about services
  that aren't installed, and your boot menu says KiroTux, with its own icon.
- **Keys that work out of the box:** the media keys (play, pause, next), Super+D and Alt+R now have their apps.
- **Tested** on five computers (laptops and desktops, NVIDIA too) and virtual machines, with real hibernate and
  wake-up.
- **Get it:** [KiroTux XFCE on Ko-fi](https://ko-fi.com/s/fa65c1dbc5).

### v26.12.15 — December 15, 2026
**Why a new ISO:** the first KiroTux XFCE: the XFCE desktop made spectacular with its own premium settings app,
built on Kiro and tested as one ISO. It is our Christmas present to you.

- **The premium settings app** (Ctrl + Alt + H), in 13 languages: a Welcome page the first time you open it, 230
  themes (50 for every day and 180 seasonal ones), a full-screen Preview of each look, Surprise me, and Look from a
  picture. Save your own looks, export and import them, and go back to your previous look.
- **You choose what gets installed:** the installer's Extras page lists the apps on the ISO in groups (browsers,
  media, editors, graphics, recording, printing, system tools, Kiro tools and more), all ticked. Untick a group, or
  press **Customize…** and untick single apps, and the installer leaves them out. Apps that depend on each other are
  ticked and unticked together, so the install never breaks on a missing piece. Everything is already on the ISO, so
  the install needs no internet. Untick every browser and the page warns you. See [Installation](Installation).
- **Choose your boot loader:** GRUB, systemd-boot or the new **Limine**, with ext4, btrfs or xfs, encrypted or not.
- **Swap and hibernation work with encryption:** one passphrase unlocks the system and its swap, and the computer
  wakes up from hibernation where it was.
- **A safer installer:** encryption improved.
- **A steadier installer:** no more crash when you change the swap choice on the partition page, and the buttons stay
  on screen on small displays.
- **Two or three screens:** the app opens on your main screen, and a look keeps the bar on the screen where XFCE
  puts it.
- **Tested on real hardware:** an Intel desktop, an NVIDIA desktop with three screens and a laptop, plus UEFI and BIOS
  virtual machines, with every boot loader, file system and swap choice.
- **Fresh software:** kernel 7.3.8 (LTS 6.18.68 as backup), XFCE 4.20, Firefox 162, Mesa 26.3 and the December Arch
  updates.
- **Get it:** [KiroTux XFCE on Ko-fi](https://ko-fi.com/s/fa65c1dbc5).
