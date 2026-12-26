# Edition: Cinnamon

**[Cinnamon](https://wiki.archlinux.org/title/Cinnamon)** is a full desktop: a panel, a menu, windows you move and resize
yourself, and its own apps for everyday work. KiroTux Cinnamon is **pure Cinnamon, on Arch**, built on Kiro, with its
own premium settings app: **230 looks**, each one click away. You pick the X11 or the Wayland session at the login
screen; X11 is preselected.

![KiroTux Cinnamon: Nemo, a terminal and the menu](images/desktop/cinnamon.webp)

More screenshots in the [Gallery](Gallery#cinnamon).

**[Get KiroTux Cinnamon on Ko-fi](https://ko-fi.com/s/1c4480bbdb)**

**Watch:** KIROTUX 052 : KiroTux Cinnamon: pure Cinnamon on Arch, with 230 looks one click away (1:15)

[![KIROTUX 052 : KiroTux Cinnamon](https://i.ytimg.com/vi/pkrNpCOaAEE/hqdefault.jpg)](https://youtu.be/pkrNpCOaAEE)

**The full tour:** KIROTUX 053 : KiroTux Cinnamon: the Linux Mint look and apps, plus a premium app with 230 looks (14:21)

[![KIROTUX 053 : KiroTux Cinnamon tour](https://i.ytimg.com/vi/PSfsGzCBs2A/hqdefault.jpg)](https://youtu.be/PSfsGzCBs2A)

## Dark and light

Five of the 230 looks, each in a dark and a light version, with Cinnamon's own apps. More in the [Gallery](Gallery#cinnamon).

| | |
|---|---|
| ![A dark look: Nemo, a terminal and the menu](images/gallery/180-cinnamon-dark-nemo-terminal-menu.jpg) | ![A light look: Nemo, a terminal and the menu](images/gallery/181-cinnamon-light-nemo-terminal-menu-2.jpg) |
| ![A dark look: Xed and Xviewer with a Kiro Atelier painting](images/gallery/182-cinnamon-dark-xed-xviewer.jpg) | ![A light look: Xed and Xviewer](images/gallery/183-cinnamon-light-xed-xviewer.jpg) |
| ![A dark look: Celluloid, Nemo and a Sticky note](images/gallery/188-cinnamon-dark-celluloid-nemo-sticky.jpg) | ![A light look: Celluloid, Nemo and a Sticky note](images/gallery/189-cinnamon-light-celluloid-nemo-sticky.jpg) |

## What's on the desktop

- **Cinnamon with its own apps:** Nemo for your files, Xed, Xreader, Xviewer, Pix, Warpinator, Hypnotix, Celluloid,
  Sticky, Bulky and more
- **Nemo's right-click menu** checks an ISO (MD5, SHA-1, SHA-256) and writes it to a USB stick, converts a picture to
  JPG or WebP or makes it your wallpaper, and opens a folder in a terminal
- **Two sessions:** X11 or Wayland, picked at the login screen; X11 is preselected and gives you everything, the dock
  included
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Logout menu** (Super + X) and the lock screen (Super + Ctrl + L)
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App#kirotux-cinnamon-premium)

## KiroTux Cinnamon Premium

- **Themes:** 50 ready-made looks for every day, each a whole look in one click, and **Look from a picture**, which
  builds a matching look around any picture. Save your own looks.
- **Seasons:** 180 more looks for nine occasions through the year, each on its own painting.
- **Panel & dock:** eight panel layouts and a dock (the dock in the X11 session).
- **Wallpaper:** Kiro Atelier paintings, KiroTux and Kiro wallpapers or Variety, in five fill modes.
- **Keyboard:** one or two layouts, switched at once in X11 and Wayland.
- **Windows, Mouse & touchpad, Keys** (every Cinnamon shortcut), **Cinnamon settings** and **Update & News**, in
  13 languages.

## Working with windows

Super + arrow keys tile a window to a side or a corner, Super + Q closes it. Ctrl + Alt + arrow keys move between
workspaces. Super opens the Cinnamon menu, Super + Shift + D opens dmenu, Super + Return a terminal and
Super + Shift + Return Nemo.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on
[Keybindings: Cinnamon](Keybindings-Cinnamon).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper.

- Arch Wiki: [Cinnamon](https://wiki.archlinux.org/title/Cinnamon)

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

Tested with a full install on a laptop with two graphics chips, with restarts, suspend and hibernate.

### v26.12.23 — December 23, 2026
**Why a new ISO:** a safer installer. Already installed? No need to reinstall: your apps and the premium app keep updating as usual. This
ISO is for new installs.

- **The installer no longer closes by itself** on the partition page when you quickly change the swap or the file
  system.
- **In French and Spanish** the "Go Back" button before the install starts reads right.
- **When memory runs low,** the system no longer closes your whole desktop.
- **The newest premium app:** the dock's icons can zoom, and every look has a new picture, taken on Cinnamon itself.
- **Fresh software:** the newest Cinnamon and Linux kernel, and the December Arch updates.
- **Tested** on a desktop with Intel graphics and in virtual machines: with and without encryption, with every boot
  loader and file system, and with real hibernate and wake-up.
- **Get it:** [KiroTux Cinnamon on Ko-fi](https://ko-fi.com/s/1c4480bbdb).

### v26.12.20 — December 20, 2026
The first KiroTux Cinnamon release, the nineteenth KiroTux edition.

- **Pure Cinnamon, on Arch:** Cinnamon with its own apps, on its own 6.8 GB ISO, UEFI and BIOS.
- **X11 and Wayland:** pick the session at the login screen; X11 is preselected.
- **KiroTux Cinnamon Premium** (Ctrl + Alt + H): 230 looks, Look from a picture, eight panel layouts and a dock,
  wallpaper, keyboard, mouse and every Cinnamon shortcut, in 13 languages.
- **The installer:** GRUB, systemd-boot or Limine; ext4, btrfs or xfs, encrypted or not. The **Extras** page lets
  you untick Office (LibreOffice), Mail (Thunderbird), everyday apps or single apps; no internet needed.
- **Tested** on an Intel desktop (picard) and a virtual machine, with GRUB, systemd-boot and Limine, ext4 and btrfs,
  in the X11 and the Wayland session.
- **Get it:** [KiroTux Cinnamon on Ko-fi](https://ko-fi.com/s/1c4480bbdb).
