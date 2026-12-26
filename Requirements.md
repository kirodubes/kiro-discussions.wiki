# Requirements

| | Minimum |
|---|---|
| CPU | 64-bit (x86_64) |
| Firmware | UEFI (KiroTux XFCE, awesome, Bspwm, Qtile, i3, Leftwm, Ohmychadwm, Chadwm, Dusk, Herbstluftwm, Xmonad, Cinnamon, Plasma, GNOME and MATE: UEFI or BIOS) |
| Memory | 2 GB RAM (more is better for a Wayland desktop) |
| Disk | 25 GB free |
| USB stick | big enough for an ISO of about 4.5 to 4.9 GB (5.1 GB for KiroTux awesome, KiroTux Bspwm, KiroTux Qtile, KiroTux i3, KiroTux Chadwm, KiroTux Dusk and KiroTux Herbstluftwm, 5.2 GB for KiroTux Xmonad, 5.4 GB for KiroTux Leftwm, 5.3 GB for KiroTux Ohmychadwm, 6.6 GB for KiroTux XFCE, 6.7 GB for KiroTux MATE, 6.8 GB for KiroTux Cinnamon and KiroTux GNOME, 7.4 GB for KiroTux Plasma) |
| Internet | recommended during installation, not required |

The installer checks memory and disk space before it lets you continue.

## Graphics

The Wayland editions depend on the graphics driver more than an X11 desktop does; KiroTux XFCE, KiroTux awesome, KiroTux Bspwm, KiroTux Qtile, KiroTux i3, KiroTux Leftwm, KiroTux Ohmychadwm, KiroTux Chadwm, KiroTux Dusk, KiroTux Herbstluftwm and KiroTux Xmonad run on X11; KiroTux Cinnamon runs on X11 and has a Wayland session too.
Pick the right driver in the boot menu: see the NVIDIA question in the [FAQ](FAQ).

Every release is tested before it ships: v26.12.25 (MATE) on two desktops (NVIDIA with three screens, and Intel), a laptop with Intel and AMD graphics, and UEFI and BIOS virtual machines, v26.12.25 (GNOME) on two desktops (NVIDIA with three screens, and Intel), a laptop with Intel and NVIDIA graphics, and UEFI and BIOS virtual machines, v26.12.24 (Plasma) on two desktops (NVIDIA with three screens, and Intel with two) and virtual machines, v26.12.23 (awesome, Bspwm, Chadwm, Dusk, Herbstluftwm, i3, Leftwm and Xmonad) on UEFI and BIOS virtual machines, v26.12.23 (Cinnamon) on an Intel desktop and UEFI and BIOS virtual machines, v26.12.23 (XFCE) on an Intel desktop and virtual machines, v26.12.23 (Ohmychadwm) on UEFI and BIOS virtual machines, v26.12.19 (Xmonad) on two desktops (Intel, and NVIDIA with three screens) and UEFI and BIOS virtual machines, v26.12.19 (Herbstluftwm) on two desktops (Intel, and NVIDIA with three screens) and UEFI and BIOS virtual machines, v26.12.19 (Dusk) on two desktops (Intel, and NVIDIA with three screens) and UEFI and BIOS virtual machines, v26.12.18 (Chadwm) on two desktops (Intel, and NVIDIA with three screens) and UEFI and BIOS virtual machines, v26.12.18 (Ohmychadwm) on two desktops (Intel, and NVIDIA with three screens) and UEFI and BIOS virtual machines, v26.12.18 (Leftwm) on two desktops (Intel, and NVIDIA with three screens) and UEFI and BIOS virtual machines, v26.12.17 (i3) on two desktops (Intel, and NVIDIA with three screens) and UEFI and BIOS virtual machines, v26.12.17 (Qtile) on two desktops (Intel, and NVIDIA
with three screens) and UEFI and BIOS virtual machines, v26.12.17 (Bspwm) on two desktops (Intel, and NVIDIA
with three screens) and UEFI and BIOS virtual machines, v26.12.16 (awesome) on two desktops (Intel, and NVIDIA
with three screens), three laptops (Intel + AMD, NVIDIA with PRIME, and an old BIOS laptop with an NVIDIA Fermi card
on nouveau) and UEFI and BIOS virtual machines, v26.12.16 (XFCE) installer on five computers (laptops and desktops, NVIDIA too) and UEFI and BIOS virtual machines, v26.12.15 (XFCE) on an Intel desktop, an NVIDIA desktop
with three screens, a laptop and UEFI and BIOS virtual machines, v26.11.01 on two desktops (Intel and NVIDIA
Turing), every edition installed on both, v26.10.08 on two desktops (Intel and NVIDIA Turing)
and a laptop (Intel + NVIDIA Pascal), v26.10.07 on three desktops and two laptops.

## Secure Boot

Turn Secure Boot off. The ISO isn't signed for it.

## Virtual machines

Use QEMU/KVM (virt-manager) with 3D acceleration if you want to try KiroTux in a VM.
VirtualBox has problems with the desktop shell; see [Known Issues](Known-Issues).
