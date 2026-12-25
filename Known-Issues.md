# Known Issues

## NVIDIA 620 driver: black screen after login with two or more screens

**Who:** an NVIDIA card with **two or more screens**, on a Wayland desktop, with NVIDIA driver 620
(`pacman -Q nvidia-utils` shows 620.x). After login the screens stay black, while the desktop runs behind them.

**Why:** a bug in NVIDIA's 620 driver, NVIDIA bug 7126445
([open-gpu-kernel-modules #1553](https://github.com/NVIDIA/open-gpu-kernel-modules/issues/1553)). No fixed driver yet.

**Fixed in the ISO:** all seven KiroTux editions set the fix by themselves from v26.12.01 on (Hyprland DMS and
Niri DMS already from v26.11.28).

**Fix it on an installed system:**
1. Screen black? Reboot, and **at the login screen** (before you log in) press `Ctrl + Alt + F3` and log in on the
   text console. On a working desktop, just open a terminal.
2. Run:
   ```
   sudo pacman -Syu
   sudo pacman -S kiro-hwd
   ```
   `kiro-hwd` writes `/etc/modprobe.d/11-kiro-hwd-flip.conf` with `options nvidia_modeset opportunistic_flip_sync=0`
   and keeps it in step with your driver: it goes away by itself once NVIDIA ships a fixed driver.
3. `sudo reboot`. Check it with `cat /sys/module/nvidia_modeset/parameters/opportunistic_flip_sync`: it should show `N`.

**Plan B, if it is still black:** go back to driver 615.78.08, which doesn't have the bug:
```
sudo pacman -U https://archive.archlinux.org/packages/n/nvidia-utils/nvidia-utils-615.78.08-2-x86_64.pkg.tar.zst \
  https://archive.archlinux.org/packages/n/nvidia-open-dkms/nvidia-open-dkms-615.78.08-2-x86_64.pkg.tar.zst \
  https://archive.archlinux.org/packages/n/nvidia-settings/nvidia-settings-615.78.08-1-x86_64.pkg.tar.zst \
  https://archive.archlinux.org/packages/o/opencl-nvidia/opencl-nvidia-615.78.08-2-x86_64.pkg.tar.zst
```
Then add `IgnorePkg = nvidia-utils nvidia-open-dkms nvidia-settings opencl-nvidia` under `[options]` in
`/etc/pacman.conf` (on a line of its own, no comment behind it) and reboot. Remove that line again once NVIDIA ships
a fixed driver. Questions: [Discussions #137](https://github.com/kirodubes/kiro-discussions/discussions/137).

## NVIDIA: black login screen at startup

**Who:** an NVIDIA card, one screen or more. Sometimes, right after a start (often after a kernel update), the login
screen stays black or the login loops, and `journalctl -b -u sddm` shows `Failed to read display number from pipe`.

**Why:** the login screen started before NVIDIA's driver was ready.

**Fixed in the ISO:** all seven KiroTux editions from v26.12.01 on: the login screen waits until the driver is
ready, on the live ISO and after install. The wait is a fraction of a second.

**Fix it on an installed system:**
1. Screen black? Press `Ctrl + Alt + F3` and log in on the text console.
2. Run `sudo pacman -Syu`. The `kiro-hwd` update sets the wait by itself, once. If you never had `kiro-hwd`,
   run `sudo pacman -S kiro-hwd`, then `sudo kiro-hwd drm-wait`.
3. `sudo reboot`. Check it with `ls /etc/udev/rules.d/71-kiro-hwd-nvidia-drm.rules`: the file should be there.

## VirtualBox: the desktop shell doesn't show properly (DMS editions)

DankMaterialShell needs proper 3D acceleration. In VirtualBox the bar can be missing, or the graphics can break,
depending on the graphics controller.

**Use QEMU/KVM instead** (virt-manager), with a `virtio` graphics card and 3D acceleration turned on.

Hyprland Noctalia runs fine in VirtualBox (VBoxSVGA): the bar and the installer come up as usual. The screen
stays at 1024x768 there, a VirtualBox limit.

Niri Noctalia runs fine in VirtualBox too, with the VMSVGA graphics controller and 3D acceleration on.

Wayfire comes up in VirtualBox even without 3D acceleration: it then draws in software, so the cube, expo and
wobbly windows are slow there. On real hardware they run smoothly.

---

More issues will be listed here as they are found. Report a problem on the
[Discussions board](https://github.com/kirodubes/kiro-discussions/discussions).

## KiroTux XFCE and awesome: "fsck.xfs: execute failed" at boot (xfs only)

**Who:** KiroTux XFCE or KiroTux awesome installed on the **xfs** file system. The boot log shows
`fsck: /usr/bin/fsck.xfs: execute failed` and "fsck failed with exit status 8", then "Ignoring error".

**Is it a problem?** No. xfs checks itself when it mounts and doesn't use fsck at boot; the system starts normally.
The message is cosmetic: the system starts normally and nothing needs to be done.

## KiroTux XFCE: the installer is partly English in other languages

**Who:** you pick another language on the installer's Welcome page.

**What you see:** the pages follow your language, but the tabs along the top stay English, and so do some lines on
the Summary page and the "Continue with Installation?" question. The installed system is fully in your language.

**Why:** the tabs are fixed for the next ISO. The other lines come from the Calamares installer itself, whose
translations aren't complete yet for every language.

**Fixed** in KiroTux awesome v26.12.16: every install step and the tabs follow your language.

## GNOME: no screen lock

**Who:** KiroTux GNOME. There is no lock in the menu, and the lock shortcut does nothing.

**Why:** GNOME can only lock the screen when its own login screen, GDM, runs. KiroTux uses SDDM on every edition.

**What does work:** the screen goes dark by itself after 15 minutes, and you can log out with `Super + X`. After a suspend your
desktop is back without a password, so log out first if other people can reach your computer.
