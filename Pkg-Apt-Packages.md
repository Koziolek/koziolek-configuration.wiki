# `packages/commons/apt_packages.sh`

Wspólna lista pakietów apt — sourcowana (nie wykonywana) przez
[[Pkg-Initial-Ubuntu]], [[Pkg-Update-Ubuntu]], [[Pkg-Initial-Vanilla]] i
[[Pkg-Update-Vanilla]]
(kontener Vanilla OS jest debianowy, patrz [[Pkg-Initial-Vanilla]]).
Same deklaracje tablic bash, żadnej logiki.

Celowo **bez** `curl`/`wget` — to minimalny bootstrap, instalowany osobno
w każdym skrypcie wołającym (tablica `minimal_tools` zdefiniowana tam, nie
tutaj) **przed** czymkolwiek innym — kolejne kroki (SDKMAN, asdf, `gh`)
pobierają zasoby przez `curl`.

## Tablice

| Tablica | Zawartość (skrót) |
|---|---|
| `system_tools` | `git vim unzip zip tree tmux htop thefuck neofetch hub xdotool` + klient PostgreSQL |
| `security_tools` | `gnupg gnupg2 libpam-u2f fido2-tools scdaemon pcscd openssh-client opensc` |
| `graphics_libs` | biblioteki Mesa/OpenGL/Vulkan |
| `gui_libs` | `libgdk-pixbuf2.0-0 libxcb-xtest0 libxcb-xinerama0` (GConf usunięty — zniknął z Debiana/Ubuntu lata temu) |
| `image_tools` | `libheif-examples` (konwersja HEIC — patrz [[Fd-090-Image]]) |
| `diag_tools` | `memtester stress-ng dmidecode pciutils lm-sensors smartmontools nvme-cli gdb libinput-tools rocminfo` |
| `boxes_vm` | `gnome-boxes qemu-kvm libvirt-daemon-system` |

`security_tools` mapuje wprost na wymagania modułów podpisywania
sprzętowego (oba backendy [[Fd-155-Git-Signing]]): `scdaemon`/`pcscd` dla
GPG-karty, `openssh-client` dla SSH-sk; `opensc` dla [[Fd-157-Maven-Signing]].

## Zobacz też

- [[Pkg-Initial-Ubuntu]] / [[Pkg-Update-Ubuntu]] — konsumenci.
- [[Pkg-Yum-Packages]] / [[Pkg-Brew-Packages]] — odpowiedniki dla
  RedHat/macOS (te same nazwy tablic, przemapowane nazwy pakietów).
