# Release Notes

One entry per KiroTux ISO release, newest first. Each heading names its edition.

## Hyprland DMS v26.11.28 — November 28, 2026
**Why a new ISO:** NVIDIA's new 620 driver gave a black screen after login on machines with two or more screens.
This ISO fixes that, brings a better installer and a month of premium-app work.

### No black screen with NVIDIA and two or more screens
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

### A better installer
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

### The premium settings app (Ctrl + Alt + H)
- **Themes:** save your whole look and get it back later, or pick one of 12 built-in themes made on the KiroTux
  paintings. A theme also sets your Qt apps and the picture on the login screen. **Kiro default** puts everything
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

### Also new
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

## Hyprland Caelestia v26.11.09 — November 9, 2026
**Why a new ISO:** the first KiroTux Hyprland Caelestia release: Hyprland with the Caelestia desktop shell, built on
Kiro and tested as one ISO.
- **Hyprland + Caelestia:** the Hyprland tiling compositor with Caelestia as the desktop shell: a bar along the
  left edge, a frame with rounded corners around the screen, an app launcher, a dashboard (calendar, media, system
  load, weather), a notifications sidebar, a settings window and a lock screen. Caelestia is made by soramane and the
  caelestia-dots contributors (GPL-3.0); Kiro ships it as a package.
- **Colours follow the wallpaper:** Caelestia builds a Material You scheme from the wallpaper, and the shell, your GTK
  apps and the terminal recolour with it, while dark or light mode stays as you set it. Variety changes the
  wallpaper (Alt + N), Super + Shift + W picks a random Kiro wallpaper.
- **The Kiro keys:** Super + D opens the launcher, Super + S the dashboard, Super + N the notifications,
  Super + Ctrl + S the full list. Volume, media and brightness keys go through the shell, with an on-screen slider.
- **A calm screen:** the screen turns off after 15 minutes of idle and never locks by itself; it locks before sleep.
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
- **A Wayland installer:** Calamares (Qt6), with ext4 as the default file system and GRUB or systemd-boot.
- **The premium settings app** (Ctrl + Alt + H): look, windows, wallpaper, displays, keyboard, power and more. New
  for this edition: one bar on two screens (hide the bar per screen) and "Match Caelestia's frame", which rounds your
  windows to follow the frame around the screen. Power writes its times into Caelestia, so the two never fight.
- **NVIDIA:** boot line 3 installs the right NVIDIA driver during the install, including PRIME on hybrid laptops.
- **Tested on real hardware:** an Intel desktop, an NVIDIA RTX desktop with two screens and an Intel + AMD laptop,
  plus a QEMU virtual machine: install, suspend and resume, lid, brightness keys.
- **Fresh software:** kernel 7.2.14 (LTS 6.18.60 as backup), Hyprland 0.57.2, Firefox 159 and the November Arch
  updates, with the October AMD microcode.
- **Packages:** `kiro-hyprland-caelestia` 26.11-05, `caelestia-shell` 2.5.0 (on `quickshell` 0.3.2 from Arch),
  `caelestia-cli` 1.1.3, `kirotux-hyprland-premium` 26.11-10, `hyprland` 0.57.2, `kirotux-calamares` 3.4.2.r20-3,
  `kirotux-calamares-config` 26.11-22, `kiro-news` 26.11-11, `kirotux-news` 26.11-05, `kiro-gdrive` 26.10-10,
  `archlinux-tweak-tool` 26.11-26.
- **Get it:** https://ko-fi.com/s/90ab737444

## Hyprland Impasto v26.11.04 — November 4, 2026
**Why a new ISO:** the first KiroTux Hyprland Impasto release: Hyprland with the impasto desktop shell, built on Kiro
and tested as one ISO.
- **Hyprland + impasto:** the Hyprland tiling compositor with impasto as the desktop shell: an island bar, control
  center, app launcher, overview, notifications, lock screen and desktop widgets, with its own notes, tasks and games
  panels and a liquid-glass look. impasto is made by Andreu Massanet (GPL-3.0); Kiro ships it as a package.
- **Colours follow the wallpaper:** impasto builds its palette from the wallpaper, and the bar, panels, Alacritty and
  your GTK and Qt apps recolour with it. Variety changes the wallpaper (Alt + N), and the colours follow every change.
- **A painted Kiro wallpaper:** the Kiro valley, painted in impasto's style.
- **Every key can be changed:** impasto's Settings lists the key bindings and lets you remap them. The defaults are
  the Kiro keys, with impasto's panels on Super + Alt.
- **Num Lock is on when you log in.**
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
- **A Wayland installer:** Calamares (Qt6), with ext4 as the default file system and GRUB or systemd-boot.
- **The premium settings app** (Ctrl + Alt + H): look, windows, wallpaper, displays, keyboard, power and more. Where
  impasto already has a setting (idle, lock, night light, window look, keyboard layout, screens), the app hands you
  over to impasto, so the two never fight.
- **NVIDIA:** boot line 3 installs the right NVIDIA driver during the install, including PRIME on hybrid laptops.
- **Tested on real hardware:** an Intel desktop, an NVIDIA RTX desktop with two screens, an Intel + NVIDIA
  (Optimus) laptop and an Intel + AMD laptop, plus a QEMU virtual machine.
- **Fresh software:** kernel 7.2.14 (LTS 6.18.60 as backup), Hyprland 0.57.1, Firefox 159 and the November Arch
  updates, with the October AMD microcode.
- **Packages:** `kiro-hyprland-impasto` 26.11-10 (impasto v0.6.0), `kirotux-hyprland-premium` 26.11-07,
  `hyprland` 0.57.1, `quickshell` 0.3.2, `awww` 0.12.1, `hyprglass` 1.1.1, `hypr-dynamic-cursors`,
  `kirotux-calamares` 3.4.2.r20-3, `kirotux-calamares-config` 26.11-21, `kiro-news` 26.11-06,
  `kirotux-news` 26.11-04, `kiro-gdrive` 26.10-10, `archlinux-tweak-tool` 26.11-15.
- **Get it:** [KiroTux Hyprland Impasto on Ko-fi](https://ko-fi.com/s/a50edacc98). See [Hyprland Impasto](Edition-Hyprland-Impasto).

## Hyprland DMS, Hyprland Noctalia, Niri DMS, Niri Noctalia and Wayfire v26.11.01 — November 1, 2026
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

**Per edition**
- **Hyprland DMS:** colours follow the wallpaper from the first login; DankMaterialShell 2.0 (now Arch's `dux-shell`
  package; an older install is asked once on its next update to replace `dms-shell`, answer yes) and Hyprland 0.57;
  Light reaches Thunar; new shortcuts (Super + Shift + F / B / M, Super + Ctrl + A / L, Alt + volume keys); Hyprland
  starts with its watchdog; KiroTux Drive preinstalled; left Ctrl + right Ctrl switches keyboard layouts.
- **Hyprland Noctalia:** colours follow the wallpaper (Noctalia builds its palette from it); Noctalia 5.4 and
  Hyprland 0.57; Hyprland starts with its watchdog; KiroTux Drive preinstalled; left Ctrl + right Ctrl.
- **Niri DMS:** colours follow the wallpaper from the first login; DankMaterialShell 2.0; new shortcuts; two keyboard
  layouts work again after you pick them in the premium app; X11 apps start again on an installed system; the
  installer opens as a normal tiled window on real hardware; KiroTux Drive preinstalled; left Ctrl + right Ctrl.
- **Niri Noctalia:** colours follow the wallpaper; Noctalia 5.4; new shortcuts; two keyboard layouts work again;
  KiroTux Drive preinstalled; left Ctrl + right Ctrl.
- **Wayfire:** the waybar clock follows your language; workspace numbers on the bar; the bar stays up when the
  colours change; your wallpaper survives a re-login; new shortcuts (Super + K cheatsheet, Super + Shift + F / B / M,
  Super + Ctrl + A / L, Alt + volume keys).
- **Packages:** `kirotux-calamares-config` 26.11-1, `kiro-news` 26.11-02, `kirotux-news` 26.11-1, `kiro-gdrive`
  26.10-10, `archlinux-tweak-tool` 26.11-06; premium apps `kirotux-hyprland-premium` 26.10-27,
  `kirotux-niri-premium` 26.10-22, `kirotux-wayfire-premium` 26.10-13.

## Wayfire v26.10.23 — October 23, 2026
**Why a new ISO:** the first KiroTux Wayfire release. Built on Kiro (the same packages, repositories and rolling
Arch Linux base), put together and tested as one ISO for the Wayfire compositor with its 3D effects and waybar.
- **Wayfire with the effects on:** desktop cube, expo overview of all workspaces, wobbly windows, blur, window
  rotation and zoom. Windows tile by themselves.
- **A desktop that follows the wallpaper:** waybar, mako notifications and Alacritty take their colours from the
  wallpaper. Variety changes it with Alt + N / P (next, previous), Alt + T (trash) and Alt + F (favorite), and
  every change recolours the desktop. The same keys with Shift do it too.
- **Two keyboard layouts:** press both Ctrl keys to switch between them. The layout you pick in the installer is
  the one you get on first login.
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
  It even comes up in a virtual machine without 3D.
- **A Wayland installer:** Calamares, with ext4 as the default and a choice of boot loader.
- **Wayland only,** with X11 apps running through XWayland.
- **Its own login screen, file-manager setup and KiroTux News**, which tells you when a new premium app or ISO is ready.
- **The premium settings app** (Ctrl + Alt + H): look, windows, placement, wallpaper, displays, keyboard, mouse and
  touchpad, keys, power, default apps, startup apps and presets. Light or Dark recolours your apps, waybar, mako
  and Alacritty together. See [Premium Settings App](Premium-Settings-App).
- **Packages:** `kiro-wayfire` 26.10-15 (the desktop config, also free on Kiro), `kirotux-wayfire-premium` 26.10-7
  (the settings app), `kirotux-sddm-simplicity`, `kirotux-thunar`, `kirotux-news`, `python-pywal16` 3.8.15.
- **Versions:** Wayfire 0.11.0, waybar 0.15.0, kernels `linux` 7.2.11 and `linux-lts` 6.18.57.
- **Tested on:** an NVIDIA desktop (RTX 2060, both screens on the NVIDIA card), an Intel desktop, an Intel + AMD
  laptop, QEMU and VirtualBox, on ext4.

## Niri Noctalia v26.10.17 — October 17, 2026
**Why a new ISO:** the first KiroTux Niri Noctalia release. Built on Kiro (the same packages, repositories and
rolling Arch Linux base), put together and tested as one ISO for the Niri scrolling compositor with the Noctalia shell.
- **Niri + Noctalia:** windows sit side by side on an endless strip you scroll through, with Noctalia as the desktop
  shell: bar, app launcher, control center, dock, notifications, wallpaper and lock screen, in light or dark.
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
- **A Wayland installer:** Calamares, with ext4 as the default. The keyboard layout you pick is the one you get
  after the install.
- **Wayland only,** with X11 apps running through xwayland-satellite.
- **Wallpaper, clipboard and notification keys:** Variety on Alt + N (next), Alt + P (previous), Alt + F
  (favorite) and Alt + W (selector); clipboard history on Super + Shift + C, the notification center on
  Super + Shift + N.
- **Its own login screen, file-manager setup and KiroTux News**, which tells you when a new premium app or ISO is ready.
- **The premium settings app** (Ctrl + Alt + H): Light or Dark switches your apps and Noctalia together. See
  [Premium Settings App](Premium-Settings-App).
- **Packages:** `kiro-niri-noctalia` 26.10-12 and `kiro-noctalia` 26.10-03 (the desktop config, also free on Kiro),
  `kirotux-niri-premium` 26.10-11 (the settings app), `kirotux-sddm-simplicity`, `kirotux-thunar`, `kirotux-news`.
- **Versions:** Niri 26.04, Noctalia 5.3.0, kernels `linux` 7.2.10 and `linux-lts` 6.18.57.
- **Tested on:** QEMU, VirtualBox, an NVIDIA desktop (RTX 2060), an Intel desktop and a hybrid Intel + AMD laptop, on
  ext4, encrypted ext4 and btrfs.

## Hyprland Noctalia v26.10.16 — October 16, 2026
**Why a new ISO:** the first KiroTux Hyprland Noctalia release. Built on Kiro (the same packages, repositories and
rolling Arch Linux base), put together and tested as one ISO for Hyprland with the Noctalia shell.
- **Hyprland + Noctalia:** the Hyprland tiling compositor with Noctalia as the desktop shell: bar, app launcher,
  control center, dock, notifications, wallpaper and lock screen, in light or dark.
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
- **A Wayland installer:** Calamares, with ext4 (default), btrfs or xfs. The keyboard layout you pick is the one
  you get after the install.
- **Wayland only,** with X11 apps running through XWayland.
- **Its own login screen, file-manager setup and KiroTux News**, which tells you when a new premium app or ISO is ready.
- **The premium settings app** (Ctrl + Alt + H): Light or Dark switches your apps and Noctalia together, and the
  lock is Noctalia's own lock screen. See [Premium Settings App](Premium-Settings-App).
- **Packages:** `kiro-hyprland-noctalia` 26.10-04 and `kiro-noctalia` 26.10-03 (the desktop config, also free on
  Kiro), `kirotux-hyprland-premium` 26.10-18 (the settings app), `kirotux-sddm-simplicity`, `kirotux-thunar`,
  `kirotux-news`.
- **Versions:** Hyprland 0.56.2, Noctalia 5.3.0, kernels `linux` 7.2.9 and `linux-lts` 6.18.57.
- **Tested on:** QEMU, VirtualBox, an NVIDIA desktop (RTX 2060) with two screens, an Intel desktop and a hybrid
  Intel + AMD laptop.

## Niri DMS v26.10.11 — October 11, 2026
**Why a new ISO:** the first KiroTux Niri DMS release. Built on Kiro (the same packages, repositories and rolling
Arch Linux base), put together and tested as one ISO for the Niri scrolling compositor.
- **Niri + DankMaterialShell (DMS):** windows sit side by side on an endless strip you scroll through, with DMS
  as the desktop shell: bar, app launcher, control center, notification center, clipboard history and lock screen.
- **A live session that boots straight into the desktop:** try it on your hardware before you install anything.
- **A Wayland installer:** Calamares, with ext4 (default), btrfs or xfs. The keyboard layout you pick is the one
  you get after the install.
- **Wayland only,** with X11 apps running through xwayland-satellite.
- **Its own login screen, file-manager setup and KiroTux News**, which tells you when a new premium app or ISO is ready.
- **The premium settings app** (Ctrl + Alt + H). See [Premium Settings App](Premium-Settings-App).
- **Packages:** `kiro-niri-dms` 26.10-10 (the desktop config, also free on Kiro), `kirotux-niri-premium` 26.10-9
  (the settings app), `kirotux-sddm-simplicity`, `kirotux-thunar`, `kirotux-news`.
- **Versions:** Niri 26.04, DankMaterialShell 1.6.3, kernels `linux` 7.2.9 and `linux-lts` 6.18.55.
- **Tested on:** QEMU, an NVIDIA desktop (RTX 2060), an Intel desktop and a hybrid Intel + AMD laptop.

## Hyprland DMS v26.10.10 — October 10, 2026
**Why a new ISO:** KiroTux gets its own login screen and the installer is released under the KiroTux name.
- **A KiroTux login screen:** the neutral KiroTux theme (display name "KiroTux").
- **A newer installer:** Calamares 3.4.2 as `kirotux-calamares`, with its config as `kirotux-calamares-config`.
- **Updated desktop setup and premium settings app.**
- **Packages:** `kiro-hyprland-dms` 26.10-15, `kirotux-hyprland-premium` 26.10-13, `kirotux-calamares`
  3.4.2.r20, `kirotux-calamares-config` 26.10-13, `kirotux-sddm-simplicity`, `kiro-news` 26.10-02.

## Hyprland DMS v26.10.08 — October 8, 2026
**Why a new ISO:** dark theming everywhere, and the premium settings app now ships with its licence.
- **Qt apps follow the dark theme:** they use the KvGnomeDark Kvantum theme, for your user and for root.
- **Apps run as root are dark too:** GParted and Thunar (as root) no longer open in light Adwaita.
- **Galculator's display is dark.**
- **The premium settings app ships its end-user licence** (EULA v1.0: personal and household use, no sharing of
  the app or the ISO), installed at `/usr/share/licenses/kirotux-hyprland-premium/LICENSE`.
- **Packages:** `kiro-wayland-dotfiles` 26.10-03, `kiro-hyprland-dms` 26.10-13, `kiro-calamares-config-wayland`
  26.10-11, `kirotux-hyprland-premium` 26.10-12.

## Hyprland DMS v26.10.07 — October 7, 2026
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
