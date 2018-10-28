# Terminal (Framebuffer)

In my case, my gaming-machine with an nVidia card does not set an appropriate
display resolution after running syslinux and booting into Arch, this is why
two options need to be set in `/boot/syslinux/syslinux.cfg`:

- `nomodeset`
- `vga=34d`
