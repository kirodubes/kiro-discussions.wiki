# Installation

Boot the USB stick. The live session starts straight into the desktop of your edition (Hyprland or Niri with DankMaterialShell or Noctalia, Wayfire with waybar, XFCE, awesome, Bspwm, Qtile, i3, Leftwm, Ohmychadwm, Chadwm, Dusk, Herbstluftwm, Xmonad, Cinnamon, Plasma, GNOME or MATE), so you can check your
hardware (screen, Wi-Fi, sound) before you install.

Start the installer from the desktop. It's Calamares, with its steps as tabs along the top.

## Installing in a virtual machine

Use QEMU/KVM (virt-manager) with a `virtio` graphics card and 3D acceleration turned on. VirtualBox has problems with the desktop shell; see
[Known Issues: VirtualBox](Known-Issues#virtualbox-the-desktop-shell-doesnt-show-properly).

## The steps

1. **Welcome**: language, plus a check of memory and disk space.
2. **Location**: region and time zone.
3. **Keyboard**: the layout. The live session uses `us,be`; pick your own here.
4. **Partitions**: erase a whole disk, or partition by hand.
   - File system: **ext4** by default; btrfs and xfs are also available.
   - Swap: none by default. You can choose a small swap file, or swap at least the size of your RAM if you
     want hibernation.
5. **Bootloader**: **GRUB** (default, the safe choice) or **systemd-boot**, shown as cards. Not sure? Keep GRUB.
   systemd-boot is UEFI only; a BIOS machine always gets GRUB.

   ![The installer's Bootloader page: GRUB (recommended) next to systemd-boot](images/installer/bootloader.webp)

   **KiroTux XFCE** (v26.12.15), **KiroTux awesome** (v26.12.16), **KiroTux Bspwm**, **KiroTux Qtile**, **KiroTux i3** (v26.12.17), **KiroTux Leftwm**, **KiroTux Ohmychadwm**, **KiroTux Chadwm** (v26.12.18), **KiroTux Dusk**, **KiroTux Herbstluftwm** and **KiroTux Xmonad** (v26.12.19) add a third card, **Limine**: a fast, modern boot loader with a graphical menu.
   It checks every file it boots against its checksum, keeps your kernels on the EFI partition, and kernel updates
   keep its menu current on their own. UEFI only.

   ![The KiroTux XFCE Bootloader page: GRUB, systemd-boot and Limine](images/installer/bootloader-limine.webp)

6. **Extras** (KiroTux XFCE, awesome, Bspwm, Qtile, i3, Leftwm, Ohmychadwm, Chadwm, Dusk, Herbstluftwm, Xmonad, Cinnamon, Plasma, GNOME and MATE): every app on the ISO, in groups, all ticked. Untick a group and the
   installer leaves it out, or press **Customize…** and untick single apps. Apps that depend on each other are ticked
   and unticked together, so the install never breaks on a missing piece; an app another app still needs stays, and
   the page says so. Everything is already on the ISO, so nothing is downloaded. On XFCE the groups include browsers,
   graphics and recording, and unticking every browser makes the page warn you; on awesome, Bspwm, Qtile, i3, Leftwm, Ohmychadwm, Chadwm, Dusk, Herbstluftwm and Xmonad they are media, editors,
   printing, system information, backups, firewall, power tuning and packaging tools, and Firefox always stays.

   | The groups | Customize: single apps |
   |---|---|
   | ![The Extras page with two groups unticked](images/installer/extras.webp) | ![Customize with single apps unticked](images/installer/extras-customize.webp) |

7. **Users**: your name, user name, password and computer name.

   **Hibernation** (KiroTux awesome v26.12.16, KiroTux Bspwm, KiroTux Qtile and KiroTux i3 v26.12.17, KiroTux Leftwm, KiroTux Ohmychadwm and KiroTux Chadwm v26.12.18, KiroTux Dusk, KiroTux Herbstluftwm and KiroTux Xmonad v26.12.19): "Swap (with Hibernate)" works with a swap partition or a swap file,
   encrypted or not, on UEFI and BIOS; "Swap (no Hibernate)" really turns hibernation off. The Summary page shows
   whether the disk is encrypted and which swap you get.

8. **Summary**: check everything, then install.

When it's done, reboot and remove the USB stick. Continue with [First Boot](First-Boot).
