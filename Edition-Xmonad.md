# Edition: Xmonad

**[Xmonad](https://xmonad.org)** is a dynamic tiling window manager for X11 that arranges your windows for you: the
master window takes the left side and the other windows stack on the right. It is small, fast and driven by the
keyboard, with four layouts, nine workspaces and a bar on every screen. Its settings are a small Haskell program,
compiled for your user. KiroTux Xmonad sets it up the Kiro way, ready the moment it boots, and gives it its own premium
settings app: **230 looks**, each one click away. It is the eighteenth KiroTux edition, the tenth one on an X11 tiling
window manager, and another Christmas present from us to you.

![KiroTux Xmonad: Kiro TWM Tweak Tool Premium's Desktop looks on top, a terminal with look names and Thunar below, over a painting of yellow flowers](images/desktop/xmonad.webp)

More screenshots in the [Gallery](Gallery#xmonad).

**[Get KiroTux Xmonad on Ko-fi](https://ko-fi.com/s/5ae9f3e0fb)**

**Watch:** [the KiroTux Xmonad launch video](https://youtu.be/gqQ8-VcGWsw)

## What's on the desktop

- **Xmonad** with a **bar** at the top of every screen: the workspaces, the window title, sound, memory, CPU and the
  clock; the tray sits on one screen. Super + B hides or shows the bar.
- **Alacritty** as the terminal (Super + Return) and **Thunar** as the file manager (Super + Shift + Return)
- **rofi** to launch apps (Super + D or Super + Space), the app finder (Alt + F2), **Firefox** (Ctrl + Alt + F)
- **Screenshots:** Print saves the whole screen to Pictures, Super + U copies an area to the clipboard, Ctrl + Print
  and Ctrl + Shift + Print open a screenshot tool, Ctrl + Super + Print lets you pick and mark an area
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Logout menu** (Super + X) and the power menu (Super + Shift + X); Ctrl + Alt + R locks the screen and
  Ctrl + Shift + Escape opens the task manager
- **Notifications** at the bottom right, clear of the clock: updates, news and your apps' messages
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App#on-xmonad)

After the install you log straight into Kiro's own Xmonad session. The first login compiles your config, so it takes a
few seconds longer. Every key lives in `~/.config/xmonad/xmonad.hs`; Super + Shift + R compiles your change and
restarts Xmonad, and your windows stay.

## Updates don't break it

Xmonad's settings are a small Haskell program, compiled for your user. When an update brings a new Xmonad or new
Haskell libraries, KiroTux recompiles your config straight away, and the Kiro Xmonad login checks it once more.
Super + Shift + R tries your own changes first and only restarts Xmonad when they compile, so a typo does not take
your desktop away.

## Kiro TWM Tweak Tool Premium

The premium settings app of KiroTux Xmonad opens with Ctrl + Alt + H.

- **Desktop looks:** 50 ready-made looks for every day. One click sets the theme of your apps, the window colours,
  icons, cursor, wallpaper and terminal colours. On Xmonad a look colours the bar at once, and the looks with a dock
  bring it along. **Preview** shows a look full-size first.
- **Seasons:** 180 more looks for nine occasions through the year, 20 for each.
- **Your own looks:** save the look you made, export it and import it on another computer, mix the colours of one
  look with the wallpaper of another, and **Back to my previous look** undoes the last change. **Look from a
  picture** finds a matching look for any picture; **Day and night** switches between two looks by itself.
- **Theme:** the gap between windows and the border width; you see the change at once.
- **Border colours:** the border colour of the focused window and of the others.
- **Windows:** focus follows the mouse or not, and no gaps or border while a workspace shows one window.
- **Workspace labels:** how the bar names your workspaces, in eight styles: dots, numbers, Roman numerals, letters,
  shapes, icons, words or Japanese numerals.
- **Dock:** a dock on the screen edge you pick, with hundreds of dock themes; it is downloaded the first time you turn
  it on.
- **App theme:** theme, icons, cursor, font, light or dark.
- **Display, Wallpaper, Mouse & touchpad, Keyboard, Startup apps, Default apps, App placement, Keys** (every key of
  Xmonad, searchable) and **Update & News**.

Xmonad restarts in place to show a change; your windows stay.

## Working with windows

Xmonad places every new window for you. In the **tall** layout the master window takes the left side and the others
stack on the right. Super + Ctrl + M steps through the four layouts: **tall**, **wide** (the master on top, the others
below), **grid** (equal cells) and **full** (one window fills the screen below the bar). Super + F makes a window full
screen. Super + H and Super + L make the master narrower or wider, Super + I adds a master and Super + N removes one,
and Super + Shift + H and Super + Shift + L make the focused window bigger or smaller in the stack.

Super + J (or Super + Up) focuses the next window and Super + Down the previous one. Super + Shift + J and K move a
window down or up the stack, Super + Ctrl + J and K rotate the whole stack, and Super + Ctrl + Shift + Return makes the
focused window the master. Super + Q closes a window. Super + middle click lets a window float; Super with the left
mouse button moves a window and with the right one resizes it, and both make it float.

Super + Ctrl + I and Super + Ctrl + D make the gaps bigger or smaller, Super + Ctrl + T turns them off and on, and
Super + Ctrl + Shift + D puts them back to the default.

Super + 1 to 9 switches between the nine workspaces (the number row, so a Belgian AZERTY keyboard works too),
Super + Shift + 1 to 9 sends a window there, Super + Tab goes back to the previous workspace, and Super + Left and
Super + Right step through them. With more than one screen, Super + comma and Super + period move the focus to the
previous or next screen, and Super + Shift + Left and Right send the window there.

Super + Shift + R compiles your config and restarts Xmonad in place, and Ctrl + Alt + Shift + Delete leaves the
session.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Xmonad](Keybindings-Xmonad).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper. Thank you to the Xmonad developers.

- Xmonad: [Website](https://xmonad.org) · [Tutorial](https://xmonad.org/TUTORIAL.html) ·
  [Arch Wiki](https://wiki.archlinux.org/title/Xmonad)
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
- **Get it:** [KiroTux Xmonad on Ko-fi](https://ko-fi.com/s/5ae9f3e0fb).

### v26.12.19 — December 19, 2026
**Why a new ISO:** the first KiroTux Xmonad, and the tenth KiroTux edition on an X11 tiling window manager: Xmonad
set up the Kiro way, with its own premium settings app, built on Kiro and tested as one ISO. Another Christmas
present.

- **Xmonad, ready to use:** the master window on the left, the others stacked on the right, and four layouts one key
  away (Super + Ctrl + M): tall, wide, grid and full. Super + H and Super + L set the width of the master, Super + I
  and Super + N add or remove a master, and Super + middle click lets a window float. Nine workspaces and a bar on
  every screen. Kiro's keys (Super + Return for a terminal, Super + D for the launcher, Super + F full screen,
  Super + Ctrl + S for a searchable list of every key), and Kiro Atelier paintings as wallpapers with Variety.
- **Updates don't break it:** when an update brings a new Xmonad or new Haskell libraries, KiroTux recompiles your
  config straight away, and the login checks it once more. Super + Shift + R only restarts Xmonad when your change
  compiles, and your windows stay.
- **Screenshots the way you like them:** Print saves the whole screen to Pictures, Ctrl + Print and Ctrl + Shift +
  Print open a screenshot tool, Super + U copies an area to the clipboard and Ctrl + Super + Print lets you pick and
  mark an area. Alt + F2 finds any app, Ctrl + Shift + Escape opens the task manager.
- **The premium settings app** (Ctrl + Alt + H), Kiro TWM Tweak Tool Premium: 230 looks (50 for every day and 180
  seasonal ones for nine occasions through the year). On Xmonad a look colours the bar at once, and the looks with a
  dock bring it along; the Theme page sets the gap between windows and the border width, and Border colours the
  colour of the focused window's border. Look from a picture, your own looks, Day and night, and a page for every
  setting, so you never open a config file.
- **Name your workspaces:** dots, numbers, Roman numerals, letters, shapes, icons, words or Japanese numerals in the
  bar.
- **A dock with the looks that have one,** without a line across the screen.
- **Notifications that show up:** updates, news and your apps' messages appear at the bottom right of the screen,
  clear of the clock.
- **Straight into Xmonad:** after the install you log into Kiro's own Xmonad session; the first login compiles your
  config and takes a few seconds longer.
- **You choose what gets installed:** the installer's Extras page lists the apps on the ISO in groups, all ticked.
  Untick a group, or press **Customize…** and untick single apps, and the installer leaves them out. Firefox always
  stays. Everything is already on the ISO, so the install needs no internet. See [Installation](Installation).
- **Choose your boot loader:** GRUB, systemd-boot or **Limine**, with ext4, btrfs or xfs, encrypted or not. BIOS
  computers get GRUB.
- **Hibernation:** swap to a partition or a file, on UEFI and on older BIOS computers.
- **An installer in your language:** every install step is shown in your own language (14 languages), and the
  summary page says whether your disk is encrypted and which kind of swap you get.
- **Tested on two desktops (Intel, and NVIDIA with three screens) plus UEFI and BIOS virtual machines:** GRUB,
  systemd-boot and Limine; ext4, btrfs and xfs; hibernation to a partition and to a swap file; LUKS2 with Limine; an
  install in Dutch with a Belgian keyboard. Every install logs straight into Xmonad, with its config compiled at the
  first login and Kiro's system check passing.
- **Fresh software:** kernel 7.3.9 (LTS 6.18.68 as backup), xmonad 0.18.1, xmonad-contrib 0.18.2, rofi 2.1.2,
  Firefox 162 and the December Arch updates.
- **Get it:** [KiroTux Xmonad on Ko-fi](https://ko-fi.com/s/5ae9f3e0fb).
