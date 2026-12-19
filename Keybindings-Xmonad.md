# Keybindings: Xmonad

These are the default keybindings of KiroTux Xmonad. Super is the Windows key. For the other editions, see
[Keybindings: Hyprland DMS](Keybindings), [Keybindings: Awesome](Keybindings-Awesome),
[Keybindings: Bspwm](Keybindings-Bspwm), [Keybindings: Qtile](Keybindings-Qtile), [Keybindings: i3](Keybindings-i3),
[Keybindings: Leftwm](Keybindings-Leftwm), [Keybindings: Ohmychadwm](Keybindings-Ohmychadwm),
[Keybindings: Chadwm](Keybindings-Chadwm), [Keybindings: Dusk](Keybindings-Dusk),
[Keybindings: Herbstluftwm](Keybindings-Herbstluftwm) and the other Keybindings pages in the sidebar.
On the desktop, press **Super + Ctrl + S** to show this list, with a search box.
The Keys page of the [Premium Settings App](Premium-Settings-App#on-xmonad) lists every key, with a search box.
**Ctrl + Alt + H** opens Kiro TWM Tweak Tool Premium: the list below names kiro-twm-tweak-tool, which hands over to
it.

Every key lives in `~/.config/xmonad/xmonad.hs`, Xmonad's config: a small Haskell program, compiled for your user.
Change a line, then press **Super + Shift + R**: Xmonad compiles your change first and only restarts when it
compiles, so a typo does not take your desktop away; your windows stay. When an update brings a new Xmonad or new
Haskell libraries, KiroTux recompiles your config by itself.

Xmonad tiles for you: the **master** window takes the left side and the other windows stack on the right.
**Super + Ctrl + M** steps through the four layouts: tall, wide (the master on top), grid and full ("monocle" below).
**Super + H** and **Super + L** make the master narrower or wider, **Super + I** and **Super + N** add or remove a
master, and **Super + Ctrl + Shift + Return** makes the focused window the master. The workspace keys use the number
row, so they work the same on Belgian AZERTY keyboards.

Some keys start apps that are not on the KiroTux Xmonad ISO (VS Code, Vivaldi, Inkscape, GIMP, VirtualBox,
virt-manager, Spotify, Brave, Chromium, Opera, OBS Studio and Claude Code).
Install the app and its key works. All the screenshot keys (Print, Ctrl + Print, Ctrl + Shift + Print,
Ctrl + Super + Print, Super + U and Super + Ctrl + U) have their apps on the ISO.

```
── 1. Applications & Launchers ───────────────────────────────────────────────
  super + Return          alacritty (terminal)
  super + t               alacritty (terminal)
  super + KP_Enter        alacritty (terminal)
  ctrl + alt + Return     alacritty (terminal)
  ctrl + alt + t          alacritty (terminal)
  F12                     alacritty (terminal)
  ctrl + alt + End        alacritty -e btop (system monitor)
  super + shift + Return  thunar (file manager)
  super + shift + KP_Enter  thunar (file manager)
  super + shift + f       thunar (file manager)
  super + shift + b       vivaldi-stable (browser)
  super + shift + n       code (editor)
  super + shift + m       spotify
  super + space           rofi drun (app launcher)
  super + r               rofi drun (app launcher)
  super + d               rofi drun (app launcher)
  super + shift + d       dmenu_run (app launcher)
  alt + r                 rofi-theme-selector
  super + e               code (editor)
  super + F1              vivaldi-stable (browser)
  super + F2              code (editor)
  super + F3              inkscape
  super + F4              gimp
  super + F5              meld
  super + F6              vlc
  super + F7              virtualbox
  super + F8              thunar (file manager)
  super + F9              virt-manager
  super + F10             spotify
  super + F11             rofi drun (app launcher)
  super + F12             rofi drun (app launcher)
  ctrl + alt + v          vivaldi-stable (browser)
  ctrl + alt + f          firefox (browser)
  ctrl + alt + b          brave (browser)
  ctrl + alt + c          chromium (browser)
  ctrl + alt + g          chromium (browser)
  ctrl + alt + o          opera (browser)
  ctrl + alt + d          obs
  ctrl + alt + e          archlinux-tweak-tool
  ctrl + alt + a          alacritty-tweak-tool
  ctrl + alt + q          alacritty-tweak-tool
  ctrl + alt + s          fish-tweak-tool
  ctrl + alt + h          kiro-twm-tweak-tool
  ctrl + alt + z          fastfetch-tweak-tool
  ctrl + alt + w          fastfetch-tweak-tool
  ctrl + alt + p          pamac-manager
  ctrl + alt + i          kiro-iso-builder
  ctrl + alt + m          mintstick -m iso
  ctrl + alt + ,          mintstick -m iso
  ctrl + shift + Escape   xfce4-taskmanager
  alt + F2                xfce4-appfinder (collapsed)
  alt + F3                xfce4-appfinder
  super + v               pavucontrol
  super + ctrl + a        pavucontrol
  super + ctrl + shift + a  alacritty -e claude (AI agent)
  ctrl + alt + u          pavucontrol
  alt + t                 variety: trash wallpaper
  alt + n                 variety: next wallpaper
  alt + p                 variety: previous wallpaper
  alt + f                 variety: favorite wallpaper
  alt + Left              variety: previous wallpaper
  alt + Right             variety: next wallpaper
  alt + Up                variety: toggle pause
  alt + Down              variety: resume
  super + ctrl + space    variety: wallpaper selector

── 2. Window Management ───────────────────────────────────────────────────────
  super + q               close focused window
  super + shift + q       close focused window
  super + shift + c       close focused window
  super + w               close focused window
  super + ctrl + q        close all windows on this workspace
  super + f               toggle fullscreen
  super + j               focus next window
  super + Up              focus next window
  super + Down            focus previous window
  super + shift + j       move window down in stack
  super + shift + k       move window up in stack
  super + ctrl + j        rotate stack forward
  super + ctrl + k        rotate stack backward
  super + ctrl + shift + Return  promote window to master
  super + Mouse1 (drag)   move window (makes it float)
  super + Mouse2          toggle floating
  super + Mouse3 (drag)   resize window (makes it float)

── 3. Workspaces / Tags / Groups ─────────────────────────────────────────────
  super + 1..9            switch to workspace 1–9
  super + shift + 1..9    send window to workspace 1–9
  super + Tab             toggle to previous workspace
  super + Left            view previous workspace
  super + Right           view next workspace

── 4. Layout & Tiling ─────────────────────────────────────────────────────────
  super + ctrl + m        cycle layout (tall, wide, grid, monocle)
  super + h               shrink master area
  super + l               grow master area
  super + shift + h       grow focused window
  super + shift + l       shrink focused window
  super + i               increase master count
  super + n               decrease master count
  super + ctrl + t        toggle gaps on/off
  super + ctrl + i        increase gaps
  super + ctrl + d        decrease gaps
  super + ctrl + shift + d  reset gaps to default

── 5. Multi-monitor ───────────────────────────────────────────────────────────
  super + comma           focus previous monitor
  super + period          focus next monitor
  super + shift + Left    send window to previous monitor
  super + shift + Right   send window to next monitor

── 6. Multimedia & Hardware ───────────────────────────────────────────────────
  XF86AudioRaiseVolume    raise volume
  XF86AudioLowerVolume    lower volume
  XF86AudioMute           toggle mute
  XF86AudioMicMute        toggle microphone mute
  alt + XF86AudioRaiseVolume  raise volume by 1%
  alt + XF86AudioLowerVolume  lower volume by 1%
  XF86AudioPlay           play / pause (playerctl)
  XF86AudioNext           next track (playerctl)
  XF86AudioPrev           previous track (playerctl)
  XF86AudioStop           stop (playerctl)
  XF86MonBrightnessUp     increase screen brightness
  XF86MonBrightnessDown   decrease screen brightness

── 7. Screenshots ─────────────────────────────────────────────────────────────
  super + u               region screenshot to clipboard (maim)
  super + ctrl + u        fullscreen screenshot to clipboard (maim)
  Print                   full screenshot to Pictures (scrot)
  ctrl + Print            xfce4-screenshooter
  ctrl + shift + Print    gnome-screenshot (interactive)
  ctrl + super + Print    flameshot gui

── 8. System & Session ────────────────────────────────────────────────────────
  super + x               archlinux-logout
  ctrl + alt + k          archlinux-logout
  ctrl + alt + l          archlinux-logout --settings
  ctrl + alt + r          archlinux-betterlockscreen (lock screen)
  super + ctrl + l        archlinux-betterlockscreen (lock screen)
  super + shift + x       kiro-powermenu
  super + ctrl + s        kiro-keybindings (show this cheatsheet)
  super + k               kiro-keybindings (show this cheatsheet)
  super + b               toggle bar
  super + shift + space   toggle bar
  super + g               toggle compositor (fastcompmgr)
  super + shift + r       recompile xmonad.hs and restart (no restart when it does not compile)
  super + ctrl + shift + r  recompile xmonad.hs and restart
  super + shift + Escape  xkill (force-kill a window)
  ctrl + alt + Delete     close all windows on this workspace
  ctrl + alt + shift + Delete  quit xmonad
```
