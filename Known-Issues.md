# Known Issues

## VirtualBox: the desktop shell doesn't show properly (DMS editions)

DankMaterialShell needs proper 3D acceleration. In VirtualBox the bar can be missing, or the graphics can break,
depending on the graphics controller.

**Use QEMU/KVM instead** (virt-manager), with a `virtio` graphics card and 3D acceleration turned on.

Hyprland Noctalia runs fine in VirtualBox (VBoxSVGA): the bar and the installer come up as usual. The screen
stays at 1024x768 there, a VirtualBox limit.

Niri Noctalia runs fine in VirtualBox too, with the VMSVGA graphics controller and 3D acceleration on.

---

More issues will be listed here as they are found. Report a problem on the
[Discussions board](https://github.com/kirodubes/kiro-discussions/discussions).
