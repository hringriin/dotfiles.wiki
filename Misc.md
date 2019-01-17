# Misc

## Graphics Driver

In case that xorg does not startup and tells you something like
`AddScreen/ScreenInit failed for driver0` (#StupidityLOL), it is probably due
to the lack of an installed graphics driver. Use `xf86-video-intel` on Arch
Linux, if your device features an Intel graphics card. This driver is **not**
contained in the install package of my dotfiles repository, due to other
machines with different setups and hardware.

## Commands

### Checking shell syntax

Install the package `shellcheck` and run `shellcheck` on your bash script. It
will tell you what you could improve or what is wroing in your script.

### Kernel messages

`dmesg -wx`

### When was Linux installed?

`dumpe2fs $(mount | grep 'on \/ ' | awk '{print $1}') | grep 'Filesystem created:'`
