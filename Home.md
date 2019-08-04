# Welcome to the dotfiles wiki!

This will be a collection of manuals, information and other stuff, which fits a
wiki.

## Bluetooth

For Arch Linux, use the packages `bluez` and `bluez-utils` instead of
`blueman`.

To enable bluetooth, enter `bluetooth on` (see `man bluetooth`) in your shell,
ensure, that the system service is running with `systemctl status
bluetooth.service` then enter `bluetoothctl` in your shell and type `list` to
list all available bluetooth adapters.

Type `help` if you're lost or view [this][bluetooth_archwiki] article in the
Arch wiki.

## CAD

LibreCAD

## Comic Book

Do `zip -u <comic-book>.cbz </path/to/image/file.{gif,jpg,jpeg,png}` to achieve
a comic book, readable by `evince` or `zathura`.

## Disk Usage Analyzer

### Command

Start *Disk Usage Analyzer* with `baobab`

## Gnome Manual Duplex

Print two-sided

### Command

To print manual duplex use `gnome-manual-duplex`

## [Games](Games)

## [GnuPG](gnupg)

Personal quick reference

## [HDDs](HDDs)

## [LaTeX](LaTeX)

## Markdown

### [mdp](mdp)

### [Pandoc](Pandoc)

## [Misc](Misc)

## [Pacman](pacman)

Important commands

## pdfpc

Presentation of PDFs

## [PulseAudio](PulseAudio)

## [Qutebrowser](Qutebrowser)

## [Terminal (Framebuffer)](Terminal)

## Tider

Time tracking tool. Start with `tider`, reload with `tider call reload`.

## Units

Conversion tool

## [Mutt](Mutt)

Shortcuts, information, ...

## [Vim](Vim)

Shortcuts, information, ...


[bluetooth_archwiki]: https://wiki.archlinux.org/index.php/bluetooth#Installation "Arch Linux Wiki - Bluetooth"
