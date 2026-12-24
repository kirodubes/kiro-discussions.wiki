# NixOS for Arch users

A Rosetta Stone for [Kiro-NixOS](Kiro-NixOS): the command you know from Arch on the left, what you do on Kiro-NixOS next to it. The
last column is a short command that Kiro-NixOS adds for you, in fish, bash and zsh.

## The one big difference

On Arch you tell pacman what to **do**: install this, remove that. On NixOS you write down what you want to **have**, in one file,
and NixOS builds that system.

1. Open the file: `sudo nano /etc/nixos/configuration.nix`
2. Change it, and save.
3. Build it and switch to it: `sudo nixos-rebuild switch`

Every switch makes a new version of your system, a **generation**. The one you had stays in the boot menu.

## Apps

| What you want | On Arch | On Kiro-NixOS | Short |
|---|---|---|---|
| Update everything | `sudo pacman -Syu` | `kiro-nixos-update` | `update` |
| Install an app | `sudo pacman -S gimp` | Add `gimp` to the list in the file ([see below](#your-first-app)), then `sudo nixos-rebuild switch` | `nconfig`, then `nswitch` |
| Remove an app you added | `sudo pacman -Rns gimp` | Take it out of the list, then `sudo nixos-rebuild switch` | `nconfig`, then `nswitch` |
| Remove an app that came with Kiro | `sudo pacman -Rns gimp` | Put `"gimp"` in `kiro.apps.exclude`, then `sudo nixos-rebuild switch` | `nconfig`, then `nswitch` |
| Find an app | `pacman -Ss gimp` | `nix search nixpkgs gimp`, or [search.nixos.org](https://search.nixos.org/packages) | `search gimp` |
| Try an app, without installing it | not possible | `nix-shell -p hyfetch` | `try hyfetch` |
| List what is installed | `pacman -Q` | `nix-store -q --references /run/current-system/sw` | `list` |
| Which package is this command from | `pacman -Qo /usr/bin/btop` | `readlink -f $(which btop)` | |
| Get something from the AUR | `yay -S` or `paru -S` | Look in nixpkgs first: it has more than 140,000 packages | `search` |

## The system

| What you want | On Arch | On Kiro-NixOS | Short |
|---|---|---|---|
| Undo an update or a change | Downgrade packages, or put a snapshot back | `sudo nixos-rebuild switch --rollback`, or pick the previous version in the boot menu | `rollback` |
| See the versions you can go back to | `timeshift --list` | `nixos-rebuild list-generations` | `generations` |
| Clean up old packages | `sudo paccache -r` | `sudo nix-collect-garbage --delete-older-than 14d` | |
| Remove orphans | `sudo pacman -Rns $(pacman -Qdtq)` | `sudo nix-collect-garbage` | `cleanup` |
| Turn a service on for good | `sudo systemctl enable --now sshd` | `services.openssh.enable = true;` in the file, then switch | |
| Start, stop or check a service | `systemctl status sshd` | The same | |
| Change a system setting | Edit a file in `/etc` | Find the option on [search.nixos.org](https://search.nixos.org/options), put it in the file, then switch | |
| Change the language | `/etc/locale.gen`, then `locale-gen` | `i18n.defaultLocale` in the file, then switch | |
| Rebuild the initramfs or boot menu | `sudo mkinitcpio -P`, `grub-mkconfig` | Nothing to do: every switch does it | |
| Merge `.pacnew` files | `pacdiff` | They don't exist | |
| Choose where packages come from | `/etc/pacman.conf` | `/etc/nixos/flake.nix` | |
| Read the logs | `journalctl -b -p 3` | The same | |

Your own settings in `~/.config` work as they do on Arch.

## Your first app

Open the file with `nconfig` and look for this list, near the end. Add the name of your app on a line of its own:

```nix
  environment.systemPackages = with pkgs; [
    hyfetch
  ];
```

Save, and type `nswitch`. Is there a typing mistake in the file? Then you get an error, and your system stays as it was.

## Look after your system

| When | What | Command |
|---|---|---|
| Every week or two | Update. Restart when the kernel is new | `kiro-nixos-update` |
| After an update | Is everything running? You want an empty list | `systemctl --failed` |
| Something broke | Go back. Doesn't it start? Pick the previous version in the boot menu | `rollback` |
| Once a month | Remove versions older than 14 days, and what only they used | `sudo nix-collect-garbage --delete-older-than 14d` |
| When the disk fills up | See how much space is left | `df -h /` |
| After you change your configuration | Keep a copy on another disk or in git | `cp -r /etc/nixos ~/nixos-backup` |

- **Updates can be large.** One week of changes was 1.6 GB here, and took eight minutes.
- **An update that cannot be built** changes nothing: the old versions are put back, and you try again a few days later.
- **After a rollback** your file still holds the change. Correct it before you switch again, or the change comes back.
- **Cleaning up is final:** you can't go back to a version you removed. The version you use now always stays.

## What will surprise you

- **`pacman` is not there,** and neither is most of `/usr/bin`. Every app lives in its own folder in `/nix/store`.
- **Files in `/etc` are mostly read-only.** You change them through `configuration.nix`.
- **A program you download from a website often won't start,** because it looks for libraries where Arch has them. Look for it in
  nixpkgs first. The NixOS wiki explains [what else you can do](https://wiki.nixos.org/wiki/Packaging/Binaries).
- **In your own scripts,** start with `#!/usr/bin/env bash` in place of `#!/bin/bash`.
- **Leave `system.stateVersion` alone.** It is not the version you run, and you don't raise it when you update.
- **The Arch Wiki** is still great for how a program works. For how to set it up, use the NixOS wiki.

## Learn more

NixOS has good lessons of its own, all free. In this order:

1. [How Nix works](https://nixos.org/guides/how-nix-works/): the idea, in one short page
2. [First steps on nix.dev](https://nix.dev/tutorials/first-steps/): official lessons, from your first command
3. [The Nix language](https://nix.dev/tutorials/nix-language): so you can read and write `configuration.nix`
4. [NixOS & Flakes Book](https://nixos-and-flakes.thiscute.world/): a free book by a NixOS user. Kiro-NixOS uses a flake.

And to look things up:

- [NixOS manual](https://nixos.org/manual/nixos/unstable/) for the version Kiro-NixOS follows, and the [NixOS wiki](https://wiki.nixos.org/) with its [FAQ](https://wiki.nixos.org/wiki/FAQ)
- [Ubuntu vs. NixOS](https://wiki.nixos.org/wiki/Ubuntu_vs._NixOS): a longer table like this one, for people who know apt
- [Search packages](https://search.nixos.org/packages) and [search options](https://search.nixos.org/options)

On Kiro-NixOS itself: [install NVIDIA's own driver](https://github.com/kirodubes/kiro-discussions/discussions/186),
[change kernels](https://github.com/kirodubes/kiro-discussions/discussions/188), or
[ask us](https://github.com/kirodubes/kiro-discussions/discussions).
