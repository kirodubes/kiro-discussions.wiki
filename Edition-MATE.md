# Edition: MATE

**[MATE](https://wiki.archlinux.org/title/MATE)** is a full desktop: a bar, a menu, windows you move and resize yourself,
and its own apps for everyday work. KiroTux MATE is **MATE, the way you like it, on Arch**, built on Kiro, with its own
premium settings app: **230 looks**, each one click away. It runs on X11.

![KiroTux MATE: Caja, the terminal and the menu](images/desktop/mate.webp)

More screenshots in the [Gallery](Gallery#mate).

**[Get KiroTux MATE on Ko-fi](https://ko-fi.com/s/9c97ee6952)**

**Video:** [Install KiroTux MATE and a tour of the premium app](https://youtu.be/P6zLoNlhxD8) (13:38)

## Dark and light

| | |
|---|---|
| ![A dark look: Caja, the terminal and the ArchLinux Tweak Tool](images/desktop/mate-dark-1.jpg) | ![A light look: Eye of MATE, Caja and the terminal, with the bar on the left](images/desktop/mate-light-1.jpg) |
| ![A dark look: the Alacritty Tweak Tool, Caja and the terminal, with a narrow bar on the left](images/desktop/mate-dark-3.jpg) | ![A light look: Kiro Keybindings, Caja and the terminal](images/desktop/mate-light-3.jpg) |
| ![A dark look: the Fish Tweak Tool, Caja and the terminal](images/desktop/mate-dark-5.jpg) | ![A light look: Caja, the terminal and the Fastfetch Tweak Tool](images/desktop/mate-light-2.jpg) |

## What's on the desktop

- **MATE with its own apps:** Caja for your files, the Pluma editor, Atril for documents, Eye of MATE for pictures,
  Engrampa for archives, a calculator and a system monitor
- **One bar, a menu you can search by typing, and a dock** to start with; eight other layouts are one click away
- **Variety** for the wallpaper: Alt + N (next), Alt + P (previous), Alt + F (favorite), Alt + T (trash);
  [Kiro Atelier](Kiro-Atelier) paintings come with it
- **Logout menu** (Super + X) and the lock screen (Ctrl + Alt + L)
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App#kirotux-mate-premium)

## KiroTux MATE Premium

- **Themes:** 50 ready-made looks for every day, each a whole look in one click, and **Look from a picture**, which
  builds a matching look around any picture. Save your own looks.
- **Seasons:** 180 more looks for nine occasions through the year, each on its own painting.
- **Panel & dock:** nine layouts (Kiro's own, a taskbar, MATE's classic two bars, a top bar for a dock, a minimal one,
  and a bar on the left or right, narrow or wide), the dock, and **Focus mode**.
- **Wallpaper:** Kiro Atelier paintings, KiroTux and Kiro wallpapers or Variety.
- **Windows, Mouse & touchpad, Keyboard, Keys** (every MATE shortcut), **MATE settings** and **Update & News**, in
  14 languages.

A look downloads what it needs the first time you pick it.

## Working with windows

Drag a window to an edge and it fills half the screen, Super + Q closes it. Ctrl + Alt + arrow keys move between
workspaces. Alt + F1 opens the menu, Alt + F2 runs a command, Super + Return opens a terminal and
Super + Shift + Return Caja.

Press **Super + Ctrl + S** for the searchable list of all keys. All keys are on [Keybindings: MATE](Keybindings-MATE).

## Install less

On the installer's **Extras** page the apps sit in groups, all ticked. Untick **MATE apps**, or press **Customize…** and untick
single ones, and the installer leaves them out.

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper.

- [MATE website](https://mate-desktop.org) · Arch Wiki: [MATE](https://wiki.archlinux.org/title/MATE)

## Releases

Newest first. The same list for every edition: [Release Notes](Release-Notes).

### v27.01.01 — December 26, 2026
**Why a new ISO:** Some laptops with two graphics chips got a black screen instead of a desktop. This ISO fixes that, and the installer shows you what you are getting. Already installed? No need to reinstall: update as usual. This ISO is for new installs.

- **No more black screen on laptops with two graphics chips.** The new X.Org crashes when the second chip has no screen
  connected to it. The system sees that at start-up and avoids it, on the live ISO and after install.
- **A new installer slideshow** with real pictures, and a **Discover** button that shows everything on board, before or
  during the install.
- **A faster live start:** without an NVIDIA card you no longer wait up to 30 seconds.
- **The logout screen with more than one screen:** all screens go dark now, and you choose which one gets the buttons.
- **A new news page:** a picture with every item, and filters for the topics you like.
- **Fresh software:** the newest Linux kernels, the December firmware and the latest Arch updates.

Tested with a live start in a virtual machine. The installer is the same on every edition, and got full installs on other KiroTux editions.

### v26.12.25 — December 26, 2026
The first KiroTux MATE release, the twenty-second KiroTux edition.

- **MATE, the way you like it, on Arch:** MATE 1.28 with its own apps, on its own 6.7 GB ISO, UEFI and BIOS.
- **KiroTux MATE Premium** (Ctrl + Alt + H): 230 looks, Look from a picture, nine layouts for your bars and dock, Focus mode,
  wallpaper and every MATE shortcut, in 14 languages.
- **The installer:** GRUB, systemd-boot or Limine; ext4, btrfs or xfs, encrypted or not. The **Extras** page lets you untick
  MATE's apps or single apps; no internet needed.
- **Tested** on desktops with NVIDIA graphics (three screens) and Intel graphics, on a laptop with Intel and AMD graphics, and in virtual machines with UEFI and BIOS, with real suspend and hibernate.
- **Get it:** [KiroTux MATE on Ko-fi](https://ko-fi.com/s/9c97ee6952).
