# FAQ

## About KiroTux

### How does KiroTux relate to Kiro?

KiroTux is built on Kiro: the same Arch Linux base, the same repositories and the same tools. Most answers in the
[Kiro FAQ](https://kiroproject.be/#faq) apply to KiroTux too. This page covers what's different, plus the questions
people ask most.

### Is Kiro still free?

Yes. Kiro and its desktop configs stay free. KiroTux is a separate ISO line that you get with a donation.

### Is KiroTux in my language?

Since v26.11.01 the Kiro apps come in 14 languages: English, Dutch, German, French, Spanish, Italian, Brazilian Portuguese, Polish, Romanian, Hungarian, Turkish, Russian, Japanese and simplified Chinese. That covers the premium settings app, the Arch Linux
Tweak Tool, KiroTux Drive, Kiro ISO Builder and Kiro News. They follow the system language you pick in the installer;
to use another one, pick it in the language menu at the top right of the app and restart the app when it asks;
Kiro News switches with the globe button on its page. The desktop itself (bar,
launcher, Firefox, ...) follows its own upstream translations.

### What does my donation get me?

The ready-made, tested ISO and the premium settings app. See [Free Kiro vs KiroTux](Free-Kiro-vs-KiroTux).

### I'm a YouTube or Patreon member. Do I get the ISO?

No. Memberships support Kiro itself, the videos and the open code. KiroTux has its own donation:
you choose how much you give (there is a minimum), and you get the ISO plus the premium settings
app and its updates. See [Donate and Download](Donate-and-Download).

### Can I get the same desktop for free?

Yes. On Kiro, install the `kiro-hyprland-dms` package. You get the same desktop without the Wayland live session,
the Wayland installer and the premium settings app. Kiro itself comes with XFCE; KiroTux XFCE adds the premium
settings app with its 230 themes, the Extras page in the installer and the Limine boot loader. Kiro also offers awesome through ATT; KiroTux awesome adds Kiro TWM Tweak Tool Premium with its 230 looks, the Extras page and the Limine boot loader. The same holds for Bspwm, Qtile and i3: KiroTux Bspwm, KiroTux Qtile and KiroTux i3 add Kiro TWM Tweak Tool Premium, the Extras page and the Limine boot loader to Kiro's Bspwm, Qtile and i3. KiroTux Leftwm adds its premium settings app with 230 looks, the Extras page and the Limine boot loader to Kiro's Leftwm. Ohmychadwm comes with Kiro itself, next to XFCE; KiroTux Ohmychadwm adds its premium settings app with 230 looks and 18 Ohmychadwm themes, the Extras page and the Limine boot loader, on a 5.3 GB ISO with Ohmychadwm only. Kiro also offers Chadwm (`kiro-chadwm`); KiroTux Chadwm adds its premium settings app with 230 looks, the Extras page and the Limine boot loader to Kiro's Chadwm. Kiro also offers Dusk (`kiro-dusk`); KiroTux Dusk adds its premium settings app with 230 looks, the Extras page and the Limine boot loader to Kiro's Dusk. Kiro also offers Herbstluftwm (`kiro-hlwm`); KiroTux Herbstluftwm adds its premium settings app with 230 looks, the Extras page and the Limine boot loader to Kiro's Herbstluftwm. Kiro also offers Xmonad (`kiro-xmonad`); KiroTux Xmonad adds its premium settings app with 230 looks, the Extras page and the Limine boot loader to Kiro's Xmonad.

### Where do I get it?

On Ko-fi: [KiroTux Hyprland DMS](https://ko-fi.com/s/1246f80350), [KiroTux Niri DMS](https://ko-fi.com/s/b8f11814a2), [KiroTux Hyprland Noctalia](https://ko-fi.com/s/affc718633), [KiroTux Niri Noctalia](https://ko-fi.com/s/b537924811), [KiroTux Wayfire](https://ko-fi.com/s/3753d043e6), [KiroTux Hyprland Impasto](https://ko-fi.com/s/a50edacc98), [KiroTux Hyprland Caelestia](https://ko-fi.com/s/90ab737444), [KiroTux XFCE](https://ko-fi.com/s/fa65c1dbc5), [KiroTux awesome](https://ko-fi.com/s/55d455f9ea), [KiroTux Bspwm](https://ko-fi.com/s/495fed0637), [KiroTux Qtile](https://ko-fi.com/s/be5994c992), [KiroTux i3](https://ko-fi.com/s/68b8a55411), [KiroTux Leftwm](https://ko-fi.com/s/a6422f8387), [KiroTux Ohmychadwm](https://ko-fi.com/s/cdd60dc23c), [KiroTux Chadwm](https://ko-fi.com/s/47cf8ce2e9), [KiroTux Dusk](https://ko-fi.com/s/37b52d39f1), [KiroTux Herbstluftwm](https://ko-fi.com/s/81705bfaec) [KiroTux Xmonad](https://ko-fi.com/s/5ae9f3e0fb), [KiroTux Cinnamon](https://ko-fi.com/s/1c4480bbdb), [KiroTux Plasma](https://ko-fi.com/s/db64dcc422), [KiroTux GNOME](https://ko-fi.com/s/45fba30fec) or [KiroTux MATE](https://ko-fi.com/s/9c97ee6952). See [Donate and Download](Donate-and-Download).

### Is there any telemetry or tracking?

No. No phone-home, no usage statistics, no crash reporting. What you install and run stays on your machine.

## Install and boot

### It won't boot from the USB stick. What should I check?

The most common cause is **Secure Boot**: the ISO isn't signed for it, like most Arch-based ISOs. Turn Secure Boot
off in your firmware settings (usually `Del`, `F2` or `F12` at power-on, under Boot or Security).

Also make sure the USB stick was written in **image (DD) mode**: Ventoy, Rufus in DD mode, or `dd`. Copying the ISO
file onto the stick won't boot.

### I have an NVIDIA card. Which boot entry do I pick?

The boot menu has a choice for the graphics driver, and that choice carries over to the installed system:

| Boot entry | For |
|---|---|
| open drivers: AMD / Intel | AMD and Intel graphics. Removes the NVIDIA driver. |
| NVIDIA proprietary, modern | NVIDIA RTX 20-series (Turing) and newer. Keeps `nvidia-open-dkms`. |
| NVIDIA proprietary, auto-detect | Other NVIDIA cards. Kiro's own driver picker `kiro-hwd` chooses: the open driver for Turing and newer, the 580xx driver for Maxwell, Pascal and Volta; Kepler and older stay on nouveau. Needs internet. |
| safe graphics, nomodeset | When the other entries give a black screen. |

Installed with open drivers and added an NVIDIA card later? Run `kiro-hwd detect` to see what it would choose, then
`sudo kiro-hwd install`. No reinstall needed. The login screen waits for the NVIDIA driver, so it doesn't come up black.

### What are the hardware requirements?

See [Requirements](Requirements).

### Is there a 32-bit version?

No. Arch Linux dropped 32-bit in 2017, so a 32-bit KiroTux isn't possible.

### Can I try it in a virtual machine?

Yes, in QEMU/KVM with 3D acceleration. VirtualBox has problems; see [Known Issues](Known-Issues).

### "Unable to resume from device…" at boot. Is something broken?

No. If you picked swap with hibernation in the installer, every boot checks for a hibernation image and warns when
there is none. Boot continues normally. Not using hibernation? Remove `resume=` from the kernel command line.

## Daily use

### Is it stable enough for daily use?

It's a rolling release, like Arch: you get new software fast, and now and then an update breaks something.
If you want zero maintenance, this isn't for you.

### How do updates work?

The system updates with `pacman`, from the same repositories as Kiro. Your donation covers every update to the premium settings app
and every new ISO of this edition; a new ISO comes out roughly every 4 to 6 months, as work allows.
See [Updating](Updating).

### What if an update breaks something?

**Timeshift** is installed. Set it up once and take snapshots before big changes or on a schedule, then roll back
when something goes wrong. Arch also lets you downgrade a single package from the local package cache.

### Can I use systemd-boot instead of GRUB? What about Limine or rEFInd?

Yes. The installer has a **Bootloader** step: GRUB is the default, systemd-boot is the other choice (UEFI only; a
BIOS machine always gets GRUB). Pick it there, before you install.

Most people care about the bootloader because of snapshots, and here **ATT** makes life easy. Pick **btrfs** in the
partitioning step, then open the **Btrfs** tab in ATT: one click installs and configures snapper + snap-pac (a
snapshot pair on every pacman action, old pairs pruned automatically) and Btrfs Assistant to browse and restore.
Want to pick a snapshot from the boot menu? Stay on GRUB and add `grub-btrfs`.

**Limine** is the third choice in the KiroTux XFCE, awesome, Bspwm, Qtile, i3, Leftwm, Ohmychadwm, Chadwm, Dusk, Herbstluftwm and Xmonad installers (UEFI only); see
[Installation](Installation). **rEFInd** is not an installer choice and is not on the roadmap for now. Neither is a
tool to switch bootloaders on an already installed machine: one mistake there leaves the machine unbootable, so make
the choice at install time.

Watch it step by step (recorded on Kiro, the Btrfs and ATT part is the same):
[KIRO 170 · Install Kiro with Btrfs, grub-btrfs snapshots, the Calamares Tweak Tool and ATT](https://youtu.be/YuQtGL5rHEs)
and [KIRO 057 · Btrfs snapshots on Kiro: roll back any broken update in seconds](https://youtu.be/XVAou9TtYlg).

### Is there a firewall?

Yes. **firewalld** is enabled on the installed system, with **firewall-config** to manage zones and rules.

### Can I switch power profiles?

Yes. **tuned** is enabled and works through the standard power-profiles interface, so you can switch between
balanced, performance and power saving from the desktop.

### `dms doctor` says "dms.service: Disabled". Is that a problem?

No. KiroTux doesn't use the systemd user service: Hyprland starts the shell itself (`dms run`) when you log in.
Leave `dms.service` disabled.

### `dms doctor` mentions XDG_MENU_PREFIX and Dolphin. Do I need to fix that?

No. The warning is only about **Dolphin**, the KDE file manager: its "Open with" list can be empty under
Hyprland. KiroTux uses Thunar and doesn't ship Dolphin, so you can ignore it. If you install Dolphin yourself and
its "Open with" list is empty, follow the hint in the warning: set `XDG_MENU_PREFIX=plasma-` in the Hyprland
environment.

### Can I install other desktops?

The Arch Linux Tweak Tool (ATT) is included and can install other desktops. KiroTux is set up for its own
desktop, though, and the premium settings app only covers that desktop.

**Switching to another desktop? Do it in this order:**

1. Install the new desktop with ATT.
2. Reboot, and pick the new desktop on the login screen.
3. Only then remove the old desktop with ATT.

Never remove the desktop you are logged into. The login screen keeps starting a desktop that is gone, and you are
left without a working desktop after the reboot. ATT refuses to do it and asks you to log out of that desktop first.
Your settings in `~/.config` stay where they are; remove them yourself if you no longer need them.

### I don't see any wallpapers. What do I do?

Press **Alt + N**. Variety starts, downloads wallpapers from [Wallhaven](https://wallhaven.cc) and sets the next
one. After that they also show up on the Wallpaper page of the [Premium Settings App](Premium-Settings-App).
See [Keybindings](Keybindings) for the other Variety shortcuts.

## Help

### Where do I ask questions?

On the [Kiro Discussions board](https://github.com/kirodubes/kiro-discussions/discussions), or in the comments of
the [YouTube videos](https://www.youtube.com/@ErikDubois).
