# Edition: Hyprland DMS

**[Hyprland](https://github.com/hyprwm/Hyprland)** is a tiling Wayland compositor with smooth animations.
**[DankMaterialShell (DMS)](https://github.com/AvengeMedia/DankMaterialShell)** is the desktop shell on top of it:
the bar, app launcher, control center, notification center, clipboard history and lock screen.

![KiroTux Hyprland DMS desktop with the DMS control center open](images/desktop/hyprland-dms.webp)

More screenshots, dark and light, in the [Gallery](Gallery#hyprland-dms-dark-and-light).

**[Get KiroTux Hyprland DMS on Ko-fi](https://ko-fi.com/s/1246f80350)**

**Watch:** KIROTUX 003: KiroTux Hyprland DMS first look (6:21)

[![KIROTUX 003: KiroTux Hyprland DMS first look](https://i.ytimg.com/vi/eARHii6V8t0/hqdefault.jpg)](https://www.youtube.com/watch?v=eARHii6V8t0)

## What's on the desktop

- **Bar** with workspaces, system tray, clock and quick settings
- **App launcher** (Super + D or Super + Space)
- **Control center** (Super + S) and **settings** (Super + Shift + S)
- **Notification center** (Super + Shift + N) and **clipboard history** (Super + Shift + C)
- **Wallpapers** through Variety (Alt + N for the next one) and the DMS wallpaper browser (Super + Shift + W)
- **Screenshots** with Print (region) and Super + Print (whole screen), saved to `~/Pictures/Screenshots` and
  copied to the clipboard
- **Premium settings app** (Ctrl + Alt + H), see [Premium Settings App](Premium-Settings-App)

## Working with windows

Windows tile automatically. Super + arrow keys (or H, L, K) move focus; Super + Shift + arrow keys swap windows.
Super + Shift + Space toggles floating, Super + F goes fullscreen, and Super + G groups windows into tabs.

There are ten workspaces (Super + 1 to 0) and a scratchpad (Super + U).

All keys are on [Keybindings](Keybindings).

## Upstream projects

KiroTux packages and configures these projects; their own docs go deeper.

- Hyprland: [GitHub](https://github.com/hyprwm/Hyprland) · [Hyprland wiki](https://wiki.hypr.land)
- DankMaterialShell: [GitHub](https://github.com/AvengeMedia/DankMaterialShell) · [Dank Linux docs](https://danklinux.com/docs)
- Arch Wiki: [Hyprland](https://wiki.archlinux.org/title/Hyprland)

## Releases

Newest first. The same list for every edition: [Release Notes](Release-Notes).

### v27.01.01 — December 26, 2026
**Why a new ISO:** The installer shows you what you are getting, and everything on the ISO is up to date. Already installed? No need to reinstall: update as usual. This ISO is for new installs.

- **A new installer slideshow** with real pictures, and a **Discover** button that shows everything on board, before or
  during the install.
- **Gaming Tweak Tool is on board:** it sets up Steam and the right drivers for your graphics card, with 57 games one click
  away. You don't play? Untick it on the Extras page.
- **A faster live start:** without an NVIDIA card you no longer wait up to 30 seconds.
- **The logout screen with more than one screen:** all screens go dark now, and you choose which one gets the buttons.
- **A new news page:** a picture with every item, and filters for the topics you like.
- **Fresh software:** the newest Linux kernels, the December firmware and the latest Arch updates.

Tested with a full install in a virtual machine, and live on a computer with NVIDIA graphics and three screens.

### v26.12.24 — December 24, 2026
**Why a new ISO:** a safer installer, and DankMaterialShell 2.2.

- **The installer types on the keyboard you pick:** before, it kept typing US QWERTY, so on another layout your password could turn
  out different at the login screen.
- **Downloaded this ISO before noon on 24 December?** For a new install, download it again: the name is the same, the checksum of the
  new one starts with `4454a1de`.
- **A crash in the installer is fixed:** it could close by itself on the partition page when you quickly changed the
  swap or the file system.
- **In French and Spanish** the "Go Back" button before the install starts reads right.
- **When memory runs low,** the system no longer closes your whole desktop.
- **DankMaterialShell 2.2:** a Control Center with several pages, and profiles to save and switch your settings. A "What's
  New" window shows them once, at your first login.
- **The bar stays on screen at the first login:** before, it went away for a few seconds.
- **New key:** Super + Ctrl + Space opens the wallpaper selector.
- **Fresh software:** the newest premium app, Linux kernel and NVIDIA driver, and the December Arch updates.
- **Tested** in a virtual machine and on a real computer with an NVIDIA card and three screens, with real suspend, hibernate and
  wake-up.
- **Already installed?** No need to reinstall: update as usual (`sudo pacman -Syu`).

### v26.12.01 — December 1, 2026
**Why a new ISO:** a fix for NVIDIA cards at startup: the login screen now waits until the graphics driver is ready.
Plus new screen features in the premium settings app.

#### NVIDIA: the login screen waits for the driver
- **What happened:** on some starts the login screen came up before NVIDIA's driver was ready and stayed black, on
  the live ISO or after install.
- **Now:** the login screen waits until the driver is ready, on the live ISO and after install. The wait is a
  fraction of a second. Existing installs get the same fix with the next update (`sudo pacman -Syu`).

#### The premium settings app (Ctrl + Alt + H)
- **On screens:** with three or more screens the bar, the dock and the notifications can go on any combination of
  screens (Desktop colours section). Quick clicks there are never lost.
- **Arrange your screens** by dragging numbered boxes into the order they have on your desk. Screens can also go
  above or below each other. The number on each box is the number **Identify** shows on that screen.
- **Welcome** now starts with your screen (resolution and size), then Wi-Fi, and with two or more screens you can
  place each extra screen and identify it there.

#### Fresh software
- The latest Arch updates and a newer backup kernel (LTS 6.18.66).
- **Tested** on an NVIDIA desktop with three screens.

### v26.11.28 — November 28, 2026
**Why a new ISO:** a month of new features in the premium settings app, a better installer and fresh software,
plus a fix for NVIDIA's new driver, which left the screens black after login with two or more screens.

#### The premium settings app (Ctrl + Alt + H)
- **Themes:** save your whole look and get it back later, or pick one of 242 ready-made themes: 62 for every day and 180 on the
  **Seasons** page, for nine occasions through the year. Each one shows a preview, and what is missing is downloaded for you. A theme also sets your Qt apps and the picture on the login screen. **Kiro default** puts everything
  back the way it was installed.
- **Welcome:** a Welcome page with your wallpaper, colours, display and Wi-Fi, and **Try it**: a short tour with the
  keys of your own desktop. The **Welcome tour** button brings it back any time.
- **Desktop colours** (Look page): one click gives the bar, the panels, your apps and the window borders the
  colours of your wallpaper, in ten styles.
- **Day and night** can switch at sunrise and sunset for your city, worked out on your computer (nothing goes
  online).
- **Displays:** an **Identify** button shows each screen's name in big letters on that screen; resolutions are
  listed from big to small; with three or more screens, two screens on the same side no longer land on top of each
  other.
- **Power:** on laptops that support it, stop charging at 80 % or 60 % so the battery lasts longer.
- **Login screen:** optionally a different KiroTux painting every time.
- **Many fixes** around light and dark themes, forced themes and app placement.

#### A better installer
- **Dates, numbers and money follow your language.** Pick Français on the first page and the installed system uses
  French formats too (for example `fr_BE`), not only French text. Before, a language picked after the installer had
  found your location kept the US formats. Formats you set by hand on the Location page are kept.
- **"Encrypt system" is easy to find:** the checkbox on the Erase disk page is bold and blue now. It sat small under
  the swap choice and was easy to miss.
- **Easier rescue:** on UEFI the root partition gets the systemd root partition type. systemd can then find your
  system on its own, even when the boot entry or `/etc/fstab` is broken.
- **A lighter installer:** it only carries the parts KiroTux uses. The GRUB / systemd-boot choice stays.
- **Tested:** GRUB and systemd-boot, ext4 and xfs, LUKS2 encryption, a swap file, Dutch and French, on an NVIDIA
  desktop and in a QEMU virtual machine.

#### NVIDIA with two or more screens
- **What happened:** with NVIDIA's 620 driver (620.70.06 and 620.73.04), the screens stayed black after you logged
  in, while the desktop was running behind them. It is a bug in NVIDIA's driver, tracked by NVIDIA as bug 7126445
  ([open-gpu-kernel-modules #1553](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1553)). It hits Wayland
  desktops (Hyprland, KDE Plasma and others) with two or more screens, on RTX 20, 30, 40 and 50 cards.
- **The fix:** KiroTux now sets one NVIDIA driver option, `opportunistic_flip_sync=0`, while the 620 driver is
  installed. It is applied on every install path: the default NVIDIA boot line (line 2) as well as auto-detect
  (line 3), and on the live session. When NVIDIA ships a fixed driver, KiroTux removes the option by itself on that
  update; you don't have to do anything.
- **Tested** on an RTX 2060 with two screens: picture at every one of four logins, three suspends, and ten times
  screen off and on. Without the fix, the very first login was black.
- **Already installed?** Run `sudo pacman -Syu`, then `sudo pacman -S kiro-hwd`, and reboot. Screen black right now?
  At the login screen press `Ctrl + Alt + F3` and do it from the text console. See
  [Known Issues](Known-Issues) for the details and for plan B.

#### Also new
- **KiroTux wallpapers** and the **Surfn Kiro** icons come with the ISO.
- **AV1 video plays smoothly** in every video player, also without AV1 hardware decoding.
- **Fresh software:** kernel 7.3.6 (LTS 6.18.65 as backup), Hyprland 0.57.2, DankMaterialShell 2.1.2, Firefox 161,
  Mesa 26.3 and the November Arch updates.
- **Packages:** `kiro-hwd` 26.11-05, `kirotux-calamares` 3.4.2.r20-4, `kirotux-calamares-config` 26.11-24,
  `kirotux-hyprland-premium` 26.11-32, `kiro-hyprland-dms` 26.11-06, `dux-shell` 2.1.2, `hyprland` 0.57.2,
  `nvidia-utils` 620.73.04, `kirotux-wallpapers` 26.11-01, `kirotux-sddm-simplicity` 26.11-05,
  `kiro-system-files` 26.11-22, `archlinux-tweak-tool` 26.11-46.
- **Get it:** [KiroTux Hyprland DMS on Ko-fi](https://ko-fi.com/s/1246f80350). See
  [Hyprland DMS](Edition-Hyprland-DMS).

### v26.11.01 — November 1, 2026
**Why a new ISO:** the November release of all five editions: everything now follows your language, and the
installer gets a clearer boot-loader choice.

**For every edition**
- **Everything speaks your language:** the premium settings app, the Arch Linux Tweak Tool, KiroTux Drive, Kiro ISO
  Builder and Kiro News come in 14 languages: English, Dutch, German, French, Spanish, Italian, Brazilian Portuguese, Polish, Romanian, Hungarian, Turkish, Russian, Japanese and simplified Chinese. They follow your system language from the first start; the
  language menu at the top right of each app picks another. KiroTux News items are translated too.
- **A clearer boot-loader choice in the installer:** GRUB (recommended) and systemd-boot as two cards side by side,
  each with a short summary. See [Installation](Installation).
- **The premium app opens one window:** Ctrl + Alt + H while it is open brings it to the front.
- **Fresh software:** kernel 7.2.11 (`linux-lts` 6.18.60 as backup), Firefox 159 and the November Arch updates.
- **Tested on:** an NVIDIA desktop (RTX 2060, both GRUB and systemd-boot, ext4, btrfs and xfs) and an Intel desktop;
  every edition installed and checked in two system languages.

**This edition**
- Colours follow the wallpaper from the first login; DankMaterialShell 2.0 (now Arch's `dux-shell`
  package; an older install is asked once on its next update to replace `dms-shell`, answer yes) and Hyprland 0.57;
  Light reaches Thunar; new shortcuts (Super + Shift + F / B / M, Super + Ctrl + A / L, Alt + volume keys); Hyprland
  starts with its watchdog; KiroTux Drive preinstalled; left Ctrl + right Ctrl switches keyboard layouts.
- **Packages:** `kirotux-calamares-config` 26.11-1, `kiro-news` 26.11-02, `kirotux-news` 26.11-1, `kiro-gdrive`
  26.10-10, `archlinux-tweak-tool` 26.11-06; premium apps `kirotux-hyprland-premium` 26.10-27,
  `kirotux-niri-premium` 26.10-22, `kirotux-wayfire-premium` 26.10-13.

### v26.10.10 — October 10, 2026
**Why a new ISO:** KiroTux gets its own login screen and the installer is released under the KiroTux name.
- **A KiroTux login screen:** the neutral KiroTux theme (display name "KiroTux").
- **A newer installer:** Calamares 3.4.2 as `kirotux-calamares`, with its config as `kirotux-calamares-config`.
- **Updated desktop setup and premium settings app.**
- **Packages:** `kiro-hyprland-dms` 26.10-15, `kirotux-hyprland-premium` 26.10-13, `kirotux-calamares`
  3.4.2.r20, `kirotux-calamares-config` 26.10-13, `kirotux-sddm-simplicity`, `kiro-news` 26.10-02.

### v26.10.08 — October 8, 2026
**Why a new ISO:** dark theming everywhere, and the premium settings app now ships with its licence.
- **Qt apps follow the dark theme:** they use the KvGnomeDark Kvantum theme, for your user and for root.
- **Apps run as root are dark too:** GParted and Thunar (as root) no longer open in light Adwaita.
- **Galculator's display is dark.**
- **The premium settings app ships its end-user licence** (EULA v1.0: personal and household use, no sharing of
  the app or the ISO), installed at `/usr/share/licenses/kirotux-hyprland-premium/LICENSE`.
- **Packages:** `kiro-wayland-dotfiles` 26.10-03, `kiro-hyprland-dms` 26.10-13, `kiro-calamares-config-wayland`
  26.10-11, `kirotux-hyprland-premium` 26.10-12.

### v26.10.07 — October 7, 2026
**Why a new ISO:** the first KiroTux release. KiroTux is built on Kiro: the same packages, repositories and rolling
Arch Linux base, put together and tested as one ISO for one Wayland desktop.
- **Hyprland + DankMaterialShell (DMS):** the Hyprland tiling compositor with DMS as the desktop shell: bar, app
  launcher, control center, notification center, clipboard history and lock screen.
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
- **A Wayland installer:** Calamares (Qt6), set up for Wayland, with ext4 as the default file system.
- **Wayland only:** no X11 desktops on the image, configured for Wayland from the first boot.
- **Its own login screen and file-manager setup.**
- **The premium settings app** (Ctrl + Alt + H) for this desktop. See [Premium Settings App](Premium-Settings-App).
- **Packages:** `kiro-hyprland-dms` (the desktop config, also free on Kiro), `kirotux-hyprland-premium` (the
  settings app), `kirotux-sddm-simplicity-hyprland` (the login
  screen), `kirotux-thunar`.
- **Versions:** Hyprland 0.56.2, DankMaterialShell 1.6.2, kernels `linux` 7.2.9 and `linux-lts` 6.18.55.
