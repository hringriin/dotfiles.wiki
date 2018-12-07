# Misc

## Commands

### Checking shell syntax

Install the package `shellcheck` and run `shellcheck` on your bash script. It
will tell you what you could improve or what is wroing in your script.

### Kernel messages

`dmesg -wx`

### When was Linux installed?

`dumpe2fs $(mount | grep 'on \/ ' | awk '{print $1}') | grep 'Filesystem created:'`
