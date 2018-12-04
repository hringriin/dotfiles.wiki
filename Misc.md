# Misc

## Commands

### Kernel messages

`dmesg -wx`

### When was Linux installed?

`dumpe2fs $(mount | grep 'on \/ ' | awk '{print $1}') | grep 'Filesystem created:'`
