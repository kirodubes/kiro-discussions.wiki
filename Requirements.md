# Requirements

| | Minimum |
|---|---|
| CPU | 64-bit (x86_64) |
| Firmware | UEFI |
| Memory | 2 GB RAM (more is better for a Wayland desktop) |
| Disk | 25 GB free |
| USB stick | big enough for an ISO of about 4.5 GB |
| Internet | recommended during installation, not required |

The installer checks memory and disk space before it lets you continue.

## Graphics

KiroTux is a Wayland system, so the graphics driver matters more than on X11.
Hardware notes (Intel, AMD, NVIDIA) will be added here after release testing.

## Virtual machines

Use QEMU/KVM (virt-manager) with 3D acceleration if you want to try KiroTux in a VM.
VirtualBox has problems with the desktop shell; see [Known Issues](Known-Issues).
