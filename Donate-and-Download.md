# Donate and Download

KiroTux works with donations through Ko-fi: you choose the amount, above a minimum donation. Give what
KiroTux is worth to you, and you get the ISO together with the premium settings app. Your donation covers every
update to the app and every new ISO of this edition; see [Updating](Updating). After your donation you receive a
download link.

Each edition is its own donation:

- **[Get KiroTux Hyprland DMS on Ko-fi](https://ko-fi.com/s/1246f80350)**
- **[Get KiroTux Niri DMS on Ko-fi](https://ko-fi.com/s/b8f11814a2)**
- **[Get KiroTux Hyprland Noctalia on Ko-fi](https://ko-fi.com/s/affc718633)**
- **[Get KiroTux Niri Noctalia on Ko-fi](https://ko-fi.com/s/b537924811)**
- **[Get KiroTux Wayfire on Ko-fi](https://ko-fi.com/s/3753d043e6)**
- **[Get KiroTux Hyprland Impasto on Ko-fi](https://ko-fi.com/s/a50edacc98)**
- **[Get KiroTux Hyprland Caelestia on Ko-fi](https://ko-fi.com/s/90ab737444)**
- **[Get KiroTux XFCE on Ko-fi](https://ko-fi.com/s/fa65c1dbc5)**: our Christmas present to you
- **[Get KiroTux awesome on Ko-fi](https://ko-fi.com/s/55d455f9ea)**: another Christmas present
- **[Get KiroTux Bspwm on Ko-fi](https://ko-fi.com/s/495fed0637)**: another Christmas present
- **[Get KiroTux Qtile on Ko-fi](https://ko-fi.com/s/be5994c992)**: another Christmas present
- **[Get KiroTux i3 on Ko-fi](https://ko-fi.com/s/68b8a55411)**: another Christmas present
- **[Get KiroTux Leftwm on Ko-fi](https://ko-fi.com/s/a6422f8387)**: another Christmas present
- **[Get KiroTux Ohmychadwm on Ko-fi](https://ko-fi.com/s/cdd60dc23c)**: another Christmas present
- **[Get KiroTux Chadwm on Ko-fi](https://ko-fi.com/s/47cf8ce2e9)**: another Christmas present
- **[Get KiroTux Dusk on Ko-fi](https://ko-fi.com/s/37b52d39f1)**: another Christmas present
- **[Get KiroTux Herbstluftwm on Ko-fi](https://ko-fi.com/s/81705bfaec)**: another Christmas present
- **[Get KiroTux Xmonad on Ko-fi](https://ko-fi.com/s/5ae9f3e0fb)**: another Christmas present
- **[Get KiroTux Cinnamon on Ko-fi](https://ko-fi.com/s/1c4480bbdb)**
- **[Get KiroTux Plasma on Ko-fi](https://ko-fi.com/s/db64dcc422)**
- **[Get KiroTux GNOME on Ko-fi](https://ko-fi.com/s/45fba30fec)**
- **[Get KiroTux MATE on Ko-fi](https://ko-fi.com/s/9c97ee6952)**

## Verify the download

Every ISO comes with a SHA256 checksum. Check it before you write the ISO to a USB stick:

```
sha256sum -c --ignore-missing kirotux-*.iso.sha256
```

Run it in the folder with the ISO and its `.sha256` file; it prints `OK` when the download is good.
The Drive folder keeps the last few versions; `--ignore-missing` skips the ones you didn't download.
Since the v26.11.28 ISOs the `.sha256` file is the only checksum; older ISOs in the folder also have `.md5` and
`.sha1` files, which you can ignore.

## Write it to a USB stick

Any ISO writer works: Ventoy, Etcher, `dd`, or the USB image writer on Kiro.
