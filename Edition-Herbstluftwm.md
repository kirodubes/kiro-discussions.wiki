# Edition: Herbstluftwm

**[Herbstluftwm](https://herbstluftwm.org)** is a manual tiling window manager for X11: you cut the screen into
frames yourself, and every frame holds its windows in its own layout. It is small, fast and driven by the keyboard,
with nine tags, a bar on every screen and all its settings in one script, `~/.config/herbstluftwm/autostart`, that
runs at login. KiroTux Herbstluftwm sets it up the Kiro way, ready the moment it boots, and gives it its own premium
settings app: **230 looks**, each one click away. It is the seventeenth KiroTux edition, the ninth one on an X11
tiling window manager, and another Christmas present from us to you.

![KiroTux Herbstluftwm: Kiro TWM Tweak Tool Premium's Desktop looks between a list of look names and a calculator](images/desktop/herbstluftwm.webp)

More screenshots in the [Gallery](Gallery#herbstluftwm).

**[Get KiroTux Herbstluftwm on Ko-fi](https://ko-fi.com/s/81705bfaec)**

**Watch:** [the KiroTux Herbstluftwm launch video](https://youtu.be/JaewpGOlyNk)

## What's on the desktop

- **Herbstluftwm** with a **bar** at the top of every screen: the tags, the window title and the clock; the tray sits
  on the main screen. Super + B hides or shows the bar.
- **Alacritty** as the terminal (Super + Return) and **Thunar** as the file manager (Super + Shift + Return)
- **rofi** to launch apps (Super + D or Super + Space), the app finder (Alt + F2), **Firefox** (Ctrl + Alt + F)
- **Screenshots:** Print saves the whole screen to Pictures, Super + U copies an area to the clipboard, Ctrl + Print
  and Ctrl + Shift + Print open a screenshot tool, Ctrl + Super + Print lets you pick and mark an area
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Logout menu** (Super + X) and the power menu (Super + Shift + X); Ctrl + Alt + R locks the screen and
  Ctrl + Shift + Escape opens the task manager
- **Notifications** at the bottom right, clear of the clock: updates, news and your apps' messages
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App#on-herbstluftwm)

After the install you log straight into Kiro's own Herbstluftwm session. Every key and setting lives in
`~/.config/herbstluftwm/autostart`; Super + Shift + R reloads it after a change, and your windows stay.

## Kiro TWM Tweak Tool Premium

The premium settings app of KiroTux Herbstluftwm opens with Ctrl + Alt + H.

- **Desktop looks:** 50 ready-made looks for every day. One click sets the theme of your apps, the window colours,
  icons, cursor, wallpaper and terminal colours. On Herbstluftwm a look colours the bar at once, and the looks with a
  dock bring it along. **Preview** shows a look full-size first.
- **Seasons:** 180 more looks for nine occasions through the year, 20 for each.
- **Your own looks:** save the look you made, export it and import it on another computer, mix the colours of one
  look with the wallpaper of another, and **Back to my previous look** undoes the last change. **Look from a
  picture** finds a matching look for any picture; **Day and night** switches between two looks by itself.
- **Theme:** the gap between windows and the border width. They change at once, without a restart.
- **Border colours:** the border colour of the focused window and of the others.
- **Workspace labels:** how the bar names your tags, in eight styles: dots, numbers, Roman numerals, letters,
  shapes, icons, words or Japanese numerals.
- **Dock:** a dock on the screen edge you pick, with hundreds of dock themes; it is downloaded the first time you turn
  it on.
- **App theme:** theme, icons, cursor, font, light or dark.
- **Display, Wallpaper, Mouse & touchpad, Keyboard, Windows, Startup apps, Default apps, App placement, Keys** (every
  key of Herbstluftwm, searchable) and **Update & News**.

## Working with windows

Herbstluftwm does not place windows by a fixed layout for the whole screen: you cut the screen into **frames**, and
each frame holds its windows. Super + O splits the frame to the right, Super + A splits it below, Super + Ctrl + Space
explodes a frame into subframes, and Super + W merges a frame into its parent again. Every frame has its own layout:
**vertical** (stacked), **horizontal** (side by side), **max** (one window fills the frame) or **grid**; Super + P
steps through them, and new frames start side by side. Super + Q closes a window, and the frame it leaves empty goes
with it; an empty frame draws no border, so the painting behind it stays in view.

Super + H, J, K and L (or the arrow keys) move the focus to the frame in that direction, Super + Shift with the same
keys moves the window itself, and Super + Ctrl + H, J, K and L make the frame bigger or smaller. Super + C cycles the
windows within a frame. Super + F makes a window full screen, Super + Shift + F makes one window float, and Super + S
makes the whole tag float, so you place its windows wherever you like. Super with the left mouse button moves a
window, with the right one it resizes.

Super + 1 to 9 switches between the nine tags (the number row, so a Belgian AZERTY keyboard works too), Super + Shift + 1 to 9 sends a
window there, Super + Tab goes back to the previous tag, and Super + the key above Tab steps through the tags in use. With more than
one screen, Super + comma and Super + period move the focus to the previous or next screen.

Super + Shift + R reloads the autostart in place, and Ctrl + Alt + Shift + Delete leaves the session.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Herbstluftwm](Keybindings-Herbstluftwm).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper. Thank you to the Herbstluftwm developers.

- Herbstluftwm: [Website](https://herbstluftwm.org) · [Tutorial](https://herbstluftwm.org/tutorial.html) ·
  [Arch Wiki](https://wiki.archlinux.org/title/Herbstluftwm)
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
- **Fresh software:** the newest premium app and Linux kernel, and the December Arch updates.
- **Tested** in UEFI and BIOS virtual machines: with and without encryption, with real hibernate and wake-up.
- **Get it:** [KiroTux Herbstluftwm on Ko-fi](https://ko-fi.com/s/81705bfaec).

### v26.12.19 — December 19, 2026
**Why a new ISO:** the first KiroTux Herbstluftwm, and the ninth KiroTux edition on an X11 tiling window manager:
Herbstluftwm set up the Kiro way, with its own premium settings app, built on Kiro and tested as one ISO. Another
Christmas present.

- **Herbstluftwm, ready to use:** you cut the screen into frames yourself (Super + O splits right, Super + A splits
  below, Super + W merges a frame again), and every frame has its own layout: vertical, horizontal, max or grid; with
  Super + S a whole tag floats. Super + Q closes a window and the frame it leaves empty, so no empty border stays
  behind. Nine tags, a bar on every screen with the tray on the main one, and every setting in one script that runs
  at login: Super + Shift + R reloads it and your windows stay. Kiro's keys (Super + Return for a terminal, Super + D
  for the launcher, Super + F full screen, Super + Ctrl + S for a searchable list of every key), and Kiro Atelier
  paintings as wallpapers with Variety.
- **Screenshots the way you like them:** Print saves the whole screen to Pictures, Ctrl + Print and Ctrl + Shift +
  Print open a screenshot tool, Super + U copies an area to the clipboard and Ctrl + Super + Print lets you pick and
  mark an area. Alt + F2 finds any app, Ctrl + Shift + Escape opens the task manager.
- **The premium settings app** (Ctrl + Alt + H), Kiro TWM Tweak Tool Premium: 230 looks (50 for every day and 180
  seasonal ones for nine occasions through the year). On Herbstluftwm a look colours the bar at once, and the looks
  with a dock bring it along; the Theme page sets the gap between windows and the border width, and Border colours
  the colour of the focused window's border. Look from a picture, your own looks, Day and night, and a page for every
  setting, so you never open a config file.
- **Name your tags:** dots, numbers, Roman numerals, letters, shapes, icons, words or Japanese numerals in the bar.
- **A dock with the looks that have one,** without a line across the screen.
- **Notifications that show up:** updates, news and your apps' messages appear at the bottom right of the screen,
  clear of the clock.
- **Straight into Herbstluftwm:** after the install you log into Kiro's own Herbstluftwm session.
- **You choose what gets installed:** the installer's Extras page lists the apps on the ISO in groups, all ticked.
  Untick a group, or press **Customize…** and untick single apps, and the installer leaves them out. Firefox always
  stays. Everything is already on the ISO, so the install needs no internet. See [Installation](Installation).
- **Choose your boot loader:** GRUB, systemd-boot or **Limine**, with ext4, btrfs or xfs, encrypted or not. BIOS
  computers get GRUB.
- **Hibernation:** swap to a partition or a file, on UEFI and on older BIOS computers.
- **An installer in your language:** every install step is shown in your own language (14 languages), and the
  summary page says whether your disk is encrypted and which kind of swap you get.
- **Tested on two desktops (Intel, and NVIDIA with three screens) plus UEFI and BIOS virtual machines:** GRUB,
  systemd-boot and Limine; btrfs and xfs; hibernation to a partition and to a file; LUKS2 with Limine; an install in
  Dutch. Every install logs straight into Herbstluftwm, with notifications working and Kiro's system check passing.
- **Fresh software:** kernel 7.3.9 (LTS 6.18.68 as backup), herbstluftwm 0.9.6, rofi 2.1.2, Variety 0.9.2,
  Firefox 162, Mesa 26.3 and the December Arch updates.
- **Get it:** [KiroTux Herbstluftwm on Ko-fi](https://ko-fi.com/s/81705bfaec).
