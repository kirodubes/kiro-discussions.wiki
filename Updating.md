# Updating

KiroTux is a rolling release, like Arch Linux and Kiro. Update the whole system in a terminal:

```
sudo pacman -Syu
```

Update regularly, and read the output before you confirm.

System updates through `pacman` come from the same repositories as Kiro, and they are never held back.

## Premium components

Your donation covers every update to the premium settings app for KiroTux Hyprland DMS. Updates come as the app
grows; there is no fixed schedule. To get the latest version, log in to Ko-fi, open your purchase under
**Payment History**, and download what is there now.

The update is a package file. Install it from the folder you downloaded it to:

```
sudo pacman -U kirotux-hyprland-premium-*.pkg.tar.zst
```

Your own settings stay as they are; restart the app (Ctrl + Alt + H) to use the new version.

## New ISOs

Your donation also covers every new KiroTux Hyprland DMS ISO, from the same Ko-fi purchase. Only an ISO that is
substantially different, such as a new edition with another desktop, is a separate product.

A new ISO comes out roughly every 4 to 6 months, as work allows.

You don't need a new ISO to stay up to date: an installed system updates with `pacman`.
New ISOs are for new installations. See [Release Notes](Release-Notes).
