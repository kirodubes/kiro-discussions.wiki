# Kiro-NixOS

**The Kiro desktop you know, on a system you can roll back.** Curious about NixOS, but not about building a desktop from
nothing? Kiro-NixOS gives you Ohmychadwm and Xfce with the Kiro look, ready at your first login. When an update goes
wrong, you pick the previous version in the boot menu.

![Ohmychadwm on Kiro-NixOS with the system menu open](images/gallery/kiro-nixos-menu-sunset.jpg)

**[Get the Kiro-NixOS ISO on Ko-fi](https://ko-fi.com/s/5b3d7b0d3e)**

You get it with a donation, with a minimum. Every new Kiro-NixOS ISO after it is included. More pictures and answers are on
the [website](https://kiroproject.be/kiro-nixos.html).

**Watch:** Meet Kiro-NixOS (4:16)

[![Kiro-NixOS: the Kiro desktop on NixOS with Ohmychadwm and Xfce, built with AI](https://i.ytimg.com/vi/ZIYRQvEonIU/hqdefault.jpg)](https://youtu.be/ZIYRQvEonIU)

**Watch:** Install Kiro-NixOS: Calamares, pick your apps, then a first look at Ohmychadwm (13:47)

[![Install Kiro-NixOS: Calamares, pick your apps, then a first look at Ohmychadwm](https://i.ytimg.com/vi/g2ocf0NIw9Y/hqdefault.jpg)](https://youtu.be/g2ocf0NIw9Y)

> It is an experiment next to Kiro. Kiro and KiroTux stay on Arch, and nothing changes for you.

## Two desktops, you choose at login

- **Ohmychadwm:** windows arrange themselves, and Super + K shows you every key.
- **Xfce:** a panel, a start menu and windows you move with the mouse.

| | |
|---|---|
| ![Tiled windows in Ohmychadwm](images/nixos/kiro-nixos-tiled.jpg) | ![Xfce with the menu open](images/gallery/kiro-nixos-xfce.jpg) |
| Ohmychadwm | Xfce |
| ![Super + K: every key in one overview](images/nixos/kiro-nixos-keys.jpg) | ![The installer: which desktop do you want to start with](images/nixos/kiro-nixos-installer-desktop.jpg) |
| Super + K: every key in one overview | The installer shows both desktops before you pick one |

## Why NixOS

This is real NixOS, not Arch with the Nix package manager on top.

- **Go back when an update goes wrong:** every update makes a new version of your whole system. The boot menu keeps the last six.
- **All or nothing:** when an update cannot be built, nothing changes and you keep the system you had.
- **Your system in one file:** language, keyboard, users and apps are in one readable file. Use it on your next computer and
  you get the same setup again.
- **Try an app without installing it:** `nix shell nixpkgs#hyfetch` gives you the app in that terminal only.
- **More than 140,000 packages,** with new versions arriving all the time.

![The boot menu with three versions of the system](images/gallery/kiro-nixos-boot.png)

Update with one command, or choose Update in the Ohmychadwm menu:

```bash
kiro-nixos-update
```

## Install

1. Write the ISO to a USB stick and start your computer from it. You need a 64-bit computer with 25 GB of free disk space.
2. Try the desktop, then open the installer.
3. Pick the desktop to start with, and leave out the apps you don't need: a whole group, or single ones.

Everything is on the ISO, so it also installs without internet.

## Good to know

Kiro-NixOS is young, so start in a virtual machine or on a spare computer.

- **Use a whole disk.** Installing next to Windows does not work yet.
- **NVIDIA:** you start on the open driver, and you can add NVIDIA's own in a few steps.
- **pacman and the AUR** are not there: NixOS has its own packages. See
  [NixOS for Arch users](NixOS-for-Arch-Users).
- **The Kiro tweak tools** are not included: they are made for Arch.

## How-tos

- **[NixOS for Arch users](NixOS-for-Arch-Users):** the pacman commands you know, and what you do here
- [Install NVIDIA's own driver](https://github.com/kirodubes/kiro-discussions/discussions/186)
- [Change kernels](https://github.com/kirodubes/kiro-discussions/discussions/188)
- [Read more, or tell us how it went](https://github.com/kirodubes/kiro-discussions/discussions/185)

## Releases

### v26.12.23 — December 23, 2026

- **Encryption works on older BIOS computers too.** The installation used to stop at the boot loader there.
- **Swap is used on encrypted installs,** and hibernation works with it: one password unlocks both.
- **No more crash on the partition page** when you quickly change the swap, the file system or the partitions.
- **When memory runs low,** the system no longer closes your whole desktop.
- **Automatic login** works every time on NVIDIA cards with the open driver.
- **Already installed?** Run `kiro-nixos-update` and restart: you then have the last two repairs. The others are in the installer.

### v26.12.22 — December 22, 2026

The first Kiro-NixOS.

Kiro-NixOS is built on NixOS and is not an official NixOS edition. The snowflake in our logo is based on the
[NixOS logo](https://github.com/NixOS/branding) by the NixOS Project (CC BY 4.0), with changes. Thank you to the NixOS
community: have a look at [nixos.org](https://nixos.org), and support them if you can.
