# `packages/redhat/yum_packages.sh`

Wspólna lista pakietów yum — mirror [[Pkg-Apt-Packages]] (te same nazwy
tablic, nazwy pakietów przemapowane na Fedora/RHEL/CentOS/Rocky/Alma).
Sourcowana przez [[Pkg-Initial-Redhat]] i [[Pkg-Update-Redhat]].

## Tablice

| Tablica | Zawartość |
|---|---|
| `system_tools` | `git vim-enhanced unzip zip tree tmux htop thefuck neofetch hub xdotool util-linux iproute postgresql` |
| `security_tools` | `gnupg2 ca-certificates pam-u2f fido2-tools pcsc-lite openssh-clients opensc` |
| `graphics_libs` | odpowiedniki Mesa/Vulkan (`mesa-libGL`, `mesa-vulkan-drivers`...) |
| `gui_libs` | `GConf2 gdk-pixbuf2 libxcb` |
| `image_tools` | `libheif-tools` |
| `diag_tools` | `memtester stress-ng dmidecode pciutils lm_sensors smartmontools nvme-cli gdb libinput-utils` |
| `boxes_vm` | `gnome-boxes qemu-kvm libvirt-daemon libvirt-daemon-config-network` |

**EPEL wymagany** dla części pakietów (`neofetch`, `thefuck`, `nvme-cli`) na
RHEL/CentOS — obsługuje to `install_initial_packages` w
[[Pkg-Initial-Redhat]] (best-effort `yum install -y epel-release`,
brakujące pakiety pomijane przez `safe_yum_install`, nie przerywają
instalacji).

Zweryfikowane e2e na `rockylinux:9` (`test/e2e/test_initial_packages_redhat.sh` (plik testu zachował starą nazwę))
— `hub` i `gnome-boxes` pozostają niedostępne bez repo CodeReady Builder
(CRB), poza samym EPEL; `safe_yum_install` pomija je z ostrzeżeniem.

## Zobacz też

- [[Pkg-Initial-Redhat]] / [[Pkg-Update-Redhat]] — konsumenci.
- [[Pkg-Apt-Packages]] — odpowiednik dla Ubuntu/Debian/Vanilla, ten sam wzorzec tablic.
