# Pacman

## Important Commands

| Command                      | Description                                                  |
|------------------------------|--------------------------------------------------------------|
| `pacman -S`                  | Install packages from the repositories                       |
| `pacman -U`                  | Install a package from a local file                          |
| `pacman -S --asdeps`         | Install packages as dependencies of another package          |
| `pacman -Qi`                 | Display information about a package in the local database    |
| `pacman -Qs`                 | Search for packages in the local database                    |
| `pacman -Qdt`                | List all orphaned packages                                   |
| `pacman -Syy`                | Force refresh of all package lists after updating mirrorlist |
| `pacman -R`                  | Remove packages, keeping its settings and dependencies       |
| `pacman -Rns`                | Remove packages, including its settings and dependencies     |
| `pacman -Si`                 | Display information about a package in the repositories      |
| `pacman -Ss`                 | Search for packages in the repositories                      |
| `pacman -Rs $(pacman -Qtdq)` | Delete all orphaned packages                                 |
| `pacman -Sy && abs && aur`   | Update and refresh the local package, ABS and AUR databases  |
| `pacman -Sy && abs`          | Update and refresh the local package and ABS databases       |
| `pacman -Sy && aur`          | Update and refresh the local package and AUR databases       |
| `pacman -Sy`                 | Update and refresh the local package database                |
| `pacman -Syu`                | Sync with repositories before upgrading packages             |
| `pacman -Syu`                | Sync with repositories before upgrading packages             |
| `pacman -Fy`                 | Download fresh package databases from the server             |
| `pacman -Fs`                 | Search package file names for matching strings.              |
