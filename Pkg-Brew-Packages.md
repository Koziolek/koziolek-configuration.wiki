# `packages/brew_packages.sh`

Wspólna lista pakietów Homebrew — sourcowana przez [[Pkg-Initial-Mac]] i
[[Pkg-Update-Mac]]. Analogiczna struktura do [[Pkg-Apt-Packages]], ale bez
osobnych tablic `graphics_libs`/`gui_libs`/`boxes_vm` (macOS nie potrzebuje
bibliotek Mesa/GTK ani `gnome-boxes`/`qemu`).

## Tablice

| Tablica | Zawartość |
|---|---|
| `system_tools` | `git vim unzip zip tree tmux htop neofetch hub libpq kubernetes-cli pam-u2f libfido2 gnupg pinentry-mac openssh opensc` |
| `shell_tools` | `bash thefuck fd gnu-time gnu-sed coreutils` — **GNU-owe** odpowiedniki narzędzi BSD wbudowanych w macOS |
| `image_tools` | `libheif imagemagick` |
| `diag_tools` | `smartmontools gdb` (znacznie krótsza niż apt — większość `diag_tools` z Linuksa, np. `dmidecode`/`lspci`, nie ma sensu na macOS, patrz `hwinfo_*` w [[Fd-140-Diagnostic]] i [[Konteksty|Contexts]]) |

`shell_tools` istnieje, bo macOS ma **BSD**-owe `time`/`sed`, niekompatybilne
z GNU-owymi opcjami używanymi w skryptach tego repo — stąd `gnu-time`/
`gnu-sed` jako osobne pakiety (binaria `gtime`/`gsed`), nie podmiana
systemowych.

`system_tools` niesie te same pakiety bezpieczeństwa co apt
([[Pkg-Apt-Packages]]) — `pam-u2f`/`libfido2` ([[Fd-150-Fido2]]), `gnupg`/
`pinentry-mac` ([[Fd-155-Gpg-Card]]), `openssh` ([[Fd-156-Ssh-Sk-Signing]]),
`opensc` ([[Fd-157-Jar-Signing]]).

## Zobacz też

- [[Pkg-Initial-Mac]] / [[Pkg-Update-Mac]] — konsumenci.
- [[Pkg-Apt-Packages]] — odpowiednik dla Ubuntu/Debian/Vanilla.
