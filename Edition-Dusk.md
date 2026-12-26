# Edition: Dusk

**[Dusk](https://github.com/bakkeby/dusk)** is a fork of [dwm](https://dwm.suckless.org) that you set up in one text
file: a tiling window manager, small, fast and driven by the keyboard, with workspaces instead of tags, a bar on every
screen and all its settings in `dusk.cfg`, read at login, so nothing needs compiling. Every new window gets its own
place next to the others, so nothing overlaps, with 17 layouts, nine workspaces shared over your screens and three
scratchpads. KiroTux Dusk sets it up the Kiro way, ready the moment it boots, and gives it its own premium settings
app: **230 looks**, each one click away. It is the sixteenth KiroTux edition, the eighth one on an X11 tiling window
manager, and another Christmas present from us to you.

![KiroTux Dusk: Kiro TWM Tweak Tool Premium's Desktop looks between a calculator and the list of looks, over a painting of a lone winter tree](images/desktop/dusk.webp)

More screenshots in the [Gallery](Gallery#dusk).

**[Get KiroTux Dusk on Ko-fi](https://ko-fi.com/s/37b52d39f1)**

**Watch:** [the KiroTux Dusk launch video](https://youtu.be/1P2hU3EEXL8)

**Watch:** [KiroTux Dusk on three screens: workspaces per screen and 230 looks](https://youtu.be/7FMUVV0QuHs) (9:13)

## What's on the desktop

- **Dusk** with a **bar** at the top of every screen: the workspaces, the layout you are in and the window title; the
  bar of the screen you work on also shows the date and clock and the tray. Super + B hides or shows the bar.
- **Alacritty** as the terminal (Super + Return) and **Thunar** as the file manager (Super + Shift + Return)
- **Three scratchpads:** Super + W, Super + E and Super + R bring a floating terminal over whatever you are doing and
  hide it again
- **rofi** to launch apps (Super + D), the app finder (Alt + F2), **Firefox** (Ctrl + Alt + F)
- **Screenshots:** Print saves the whole screen to Pictures, Super + Shift + S lets you pick an area, Ctrl + Print and
  Ctrl + Shift + Print open a screenshot tool
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Logout menu** (Super + X) and the power menu (Super + Shift + X); Ctrl + Shift + Escape opens the task manager
- **Notifications** for updates, news and your apps' messages
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App#on-dusk)

After the install you log straight into Kiro's own Dusk session. Every key and setting lives in
`~/.config/dusk/dusk.cfg`; Super + Shift + R restarts Dusk in place after a change, and your windows stay.

## Kiro TWM Tweak Tool Premium

The premium settings app of KiroTux Dusk opens with Ctrl + Alt + H.

- **Desktop looks:** 50 ready-made looks for every day. One click sets the theme of your apps, the window colours,
  icons, cursor, wallpaper and terminal colours. On Dusk a look colours the bar and the window borders at once, and
  the looks with a dock bring it along. **Preview** shows a look full-size first.
- **Seasons:** 180 more looks for nine occasions through the year, 20 for each, with a reminder before a season ends.
- **Your own looks:** save the look you made, export it and import it on another computer, mix the colours of one
  look with the wallpaper of another, and **Back to my previous look** undoes the last change. **Look from a
  picture** finds a matching look for any picture; **Day and night** switches between two looks by itself.
- **Theme:** seven colour themes for Dusk (Kiro, Catppuccin, Dracula, Gruvbox, Nord, One Dark and Tokyo Night), plus
  the gap between windows and the border width. Dusk restarts in place and your windows stay.
- **Workspace labels:** how the bar names your workspaces, in eight styles: dots, numbers, Roman numerals, letters,
  shapes, icons, words or Japanese numerals. With more than one screen, **Workspaces per screen** pins each workspace
  to the screen you choose.
- **Dock:** a dock on the screen edge you pick, with hundreds of dock themes; it is downloaded the first time you turn
  it on.
- **App theme and Border colours:** theme, icons, cursor, font, light or dark; the border colour of the focused
  window and of the others ("Theme colours" gives the theme's own back).
- **Display, Wallpaper, Mouse & touchpad, Keyboard, Windows, Startup apps, Default apps, App placement, Keys** (every
  key of Dusk, searchable) and **Update & News**.

## Working with windows

Dusk places every new window for you, following the layout of the workspace you are on. It has 17 layouts: tile,
columns, rows, monocle (one full window), col, a floating main window, deck, three kinds of bottom stack, a centred
main window (side by side or above each other), the gapless grid, Fibonacci dwindle and spiral, tatami mats and
floating. Scroll on the layout symbol in the bar to step through them, and Super + Space goes back to the previous
one. Super + Ctrl + M mirrors the layout, Super + Ctrl + Shift + M turns it from side by side to above each other, and
Super + [ and Super + ] rotate it. Super + F makes a window full screen, and Super + Q closes it.

Super + J and Super + K move the focus to the next or previous window, Super + arrow keys to the window in that
direction; Super + Ctrl + J and Super + Ctrl + K move the window itself down or up the stack. Super + H and Super + L
make the main area smaller or bigger, Super + I and Super + U put one window more or less in it, and Super + N moves
a window to or from it. Super + G makes a window float, and Super + Z hides it (or shows it again).

Super + 1 to 9 switches between the nine workspaces (the number row, so AZERTY works too), Super + Shift + 1 to 9
sends a window there, Super + 0 shows every workspace in use on this screen, and Super + Tab goes to the next one in
use. Super + \ pins the current workspace to its screen. With more than one screen, Super + Shift + comma and Super +
Shift + period move the focus to the previous or next screen, and Super + Alt + comma and period send a window there.

Super + Shift + R restarts Dusk in place, and Super + Ctrl + Alt + Q leaves the session.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Dusk](Keybindings-Dusk).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper. Thank you to the dwm and Dusk
developers.

- Dusk: [GitHub](https://github.com/bakkeby/dusk) · [Wiki](https://github.com/bakkeby/dusk/wiki)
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
- **Get it:** [KiroTux Dusk on Ko-fi](https://ko-fi.com/s/37b52d39f1).

### v26.12.19 — December 19, 2026
**Why a new ISO:** the first KiroTux Dusk, and the eighth KiroTux edition on an X11 tiling window manager: Dusk set
up the Kiro way, with its own premium settings app, built on Kiro and tested as one ISO. Another Christmas present.

- **Dusk, ready to use:** a dwm fork with workspaces instead of tags, a bar on every screen and every setting in one
  text file that is read at login, so nothing needs compiling. 17 layouts, from tile, columns and rows to deck, grids,
  a centred main window, spiral and tatami mats. Nine workspaces shared over your screens, Super + 1 to 9 to switch
  (AZERTY keys too), and three scratchpads: Super + W, E and R bring a floating terminal over whatever you are doing
  and hide it again. Kiro's keys, and Kiro Atelier paintings as wallpapers with Variety.
- **Screenshots the way you like them:** Print saves the whole screen to Pictures, Ctrl + Print and Ctrl + Shift +
  Print open a screenshot tool, Super + Shift + S and Ctrl + Super + Print let you pick an area (Esc closes it).
  Alt + F2 finds any app, Ctrl + Shift + Escape opens the task manager.
- **The premium settings app** (Ctrl + Alt + H), Kiro TWM Tweak Tool Premium: 230 looks (50 for every day and 180
  seasonal ones). On Dusk a look colours the bar and the window borders at once, and the looks with a dock bring it
  along; the Theme page has seven colour themes for Dusk, plus gaps and border width. Look from a picture, your own
  looks, Day and night, and a page for every setting, so you never open a config file.
- **Name your workspaces:** numbers, Roman numerals, letters, shapes, icons, words or Japanese numerals in the bar,
  and with more screens you pin each workspace to a screen.
- **A dock with the looks that have one,** without a line across the screen.
- **A bar that is always there:** after a restart the bar and its clock are back within two seconds.
- **Updates reach you:** a Dusk update from Kiro is the Dusk you run.
- **Notifications that show up:** updates, news and your apps' messages.
- **Straight into Dusk:** after the install you log into Kiro's own Dusk session.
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
  Limine; installs in Dutch, German and French. Every install logs straight into Kiro's Dusk.
- **Fresh software:** kernel 7.3.9 (LTS 6.18.68 as backup), rofi 2.1.2, Variety 0.9.2, Firefox 162, Mesa 26.3 and
  the December Arch updates.
- **Get it:** [KiroTux Dusk on Ko-fi](https://ko-fi.com/s/37b52d39f1).
