# Konteksty (`bash/contexts/`)

## Problem, który rozwiązuje ten system

`$OS_TYPE` (`uname -s`) rozróżnia tylko `Darwin`/`Linux`. To za mało: Ubuntu,
Debian, Vanilla OS 2, WSL i cała rodzina RedHat/CentOS/Fedora to różne
środowiska z różnymi menedżerami pakietów i quirkami (Vanilla to kontener
`apx` + Xwayland + brak Dockera; WSL ma inny `xdg-open`; RedHat ma `yum`
zamiast `apt`). `bash/contexts/detect.sh` dokłada tę brakującą warstwę.

## Model: liść + łańcuch

**`detect_context()`** zwraca jedno słowo — **liść** najbardziej szczegółowego
kontekstu:

```
darwin | ubuntu | debian | vanilla | wsl | redhat | linux
```

Wykrywanie, w kolejności:

1. `CONFIG_CONTEXT_FORCE` (jeśli ustawione — wymuszenie na potrzeby testów/debug).
2. `uname -s` = `Darwin` → `darwin`.
3. `$WSL_DISTRO_NAME` lub `/proc/version` zawiera `microsoft`/`wsl` → `wsl`
   (WSL sprawdzane **przed** dystrybucją pod spodem, bo środowisko WSL jest
   ważniejsze niż to, że to technicznie Ubuntu).
4. `/etc/os-release`: pole `ID` → `vanilla`/`ubuntu`/`debian`/`rhel|centos|fedora|rocky|almalinux`→`redhat`.
5. Fallback po `ID_LIKE`: zawiera `debian`/`ubuntu` → `debian`; zawiera
   `rhel`/`fedora` → `redhat`.
6. Nic nie pasuje → `linux` (fallback ogólny).

Plik parsuje `/etc/os-release` przez `sed`, **nie sourcuje go** — celowo, żeby
nie wstrzykiwać obcych zmiennych do środowiska powłoki.

**`context_chain()`** rozwija liść w łańcuch **ogólny → szczegółowy**:

```
darwin  → darwin
linux   → linux
debian  → linux debian
ubuntu  → linux debian ubuntu
vanilla → linux debian vanilla
wsl     → linux debian wsl      (WSL dziedziczy apt/hub z debian.sh)
redhat  → linux redhat          (rodzina yum, osobna od debian)
```

**`load_contexts()`** (wołane z `bash/main.sh`, po wspólnej konfiguracji,
przed `bash_customs`) sourcuje `contexts/<c>.sh` dla każdego ogniwa łańcucha
po kolei — plik bardziej szczegółowy widzi i może nadpisać to, co ustawił
ogólniejszy. Np. dla `vanilla`: najpierw `linux.sh`, potem `debian.sh`, na
końcu `vanilla.sh`.

**`context_is <name>`** — sprawdza, czy `<name>` jest w łańcuchu bieżącego
kontekstu. `context_is debian` jest prawdą zarówno dla `ubuntu`, jak i dla
`vanilla` — dzięki temu kod pytający "czy jestem w rodzinie apt" nie musi
wymieniać wszystkich liści osobno.

**Dlaczego łańcuch, nie płaska lista `if`:** dodanie nowej dystrybucji z
rodziny Debian (np. Pop!_OS) to jeden nowy przypadek w `detect_context()` +
ewentualnie nowy plik liścia — reszta łańcucha (`linux`, `debian`) i cała
logika, która sprawdza `context_is debian`, działa bez zmian.

## `$CONFIG_CONTEXT` — gdzie żyje i kto go widzi

`main.sh` eksportuje `CONFIG_CONTEXT` **przed** załadowaniem podsystemów
git/services/tmux — każdy z nich może więc pytać o kontekst bez ponownego
wykrywania. To jest powód, dla którego `detect.sh` jest sourcowany tak
wcześnie w `main.sh`, osobno od `bash/main.sh`: `detect.sh` **nie może**
zależeć od helperów zdefiniowanych w `bash_functions.sh` (`log_*`,
`source_if_exists`), bo ładuje się wcześniej niż one.

`load_contexts()` używa `source_if_exists`, więc *ono* jest wołane później,
już z wnętrza `bash/main.sh`, kiedy te helpery już istnieją.

## Mapowanie kontekst → skrypt pakietów

**`context_package_suffix [ctx]`** — mapuje kontekst na sufiks nazwy skryptu
`packages/{initial,update}_packages_<sufiks>.sh`:

| Kontekst | Sufiks |
|---|---|
| `darwin` | `mac` |
| `vanilla` | `vanilla` |
| `redhat` | `redhat` |
| `ubuntu` / `debian` / `wsl` | `ubuntu` |

Zwraca kod 1 dla kontekstu nieobsługiwanego. To jest **jedyne źródło prawdy**
tego mapowania — konsumują je root-owe `initial_packages.sh`/
`update_packages.sh`. (`install.sh`, dispatcher dla świeżej maszyny bez
klonu repo, trzyma własną zduplikowaną kopię tego mapowania celowo — patrz
sekcja "Bootstrap pakietów" na stronie [[Architektura]] — bo musi działać
offline, a fetch samego `context_package_suffix` z sieci byłby zbędnym
narzutem na ścieżce testowanej bez sieci.)

**`resolve_vanilla_subsystem <ctx>`** — rozróżnia immutable host Vanilla OS
od subsystemu `apx`, po markerach `/run/.containerenv` +
`/run/host/etc/os-release`. Kod 2 = immutable host → przerwij (nie da się
tam nic zainstalować bezpośrednio, trzeba wejść do `apx`).

## Co siedzi w poszczególnych plikach

Każdy `contexts/<nazwa>.sh` trzyma **tylko** nadpisania swojej warstwy
(aliasy, `export`, redefinicje funkcji) — rzeczy wspólne dla całej rodziny
zostają wyżej w łańcuchu, w `bash_*.sh`/`functions.d/` (patrz zasada
"pośrednictwo zmiennej > redefinicja > przesunięcie wyżej" opisana na stronie
[[Architektura]]).

### `linux.sh` — baza dla wszystkich Linuksów

Aliasy wspólne dla każdego Linuksa niezależnie od dystrybucji: `cozy`
(Flatpak), `iotop` (przez `sudo`), `in-window='xdg-open'`, `alert`
(`notify-send`).

### `debian.sh` — rodzina apt (Ubuntu, Debian, Vanilla, WSL)

Instalacja `hub` przez `apt`, jeśli brak — widoczna przez `ubuntu`, `vanilla`
i `wsl`, bez duplikacji w liściach.

### `ubuntu.sh` — pusty

Celowo. Wszystko, czego Ubuntu potrzebuje, dziedziczy z `linux.sh` i
`debian.sh` — nie ma nic swoistego tylko dla Ubuntu, czego nie miałby Debian.

### `vanilla.sh` — Vanilla OS 2 (subsystem `apx`)

- `DOCKER_CLI="podman"` — Vanilla nie ma Dockera, ma podman. Funkcje w
  `functions.d/` używają `${DOCKER_CLI:-docker}`, więc ta jedna zmienna
  przełącza cały Docker-helper-kod na podman bez zmian w funkcjach.
- `fix-net` — remount `/etc/resolv.conf` z hosta (`--rbind -o rslave` z
  `/run/host/etc/resolv.conf`) — DNS w subsystemie `apx` bywa niedostępny bez
  tego.

Dwie dalsze specyficzne dla Vanilli poprawki żyją nie w `vanilla.sh`, tylko
w `packages/initial_packages_vanilla.sh`/`update_packages_vanilla.sh` (baza
= Debian sid, więc apt tam ma inny zestaw kandydatów pakietów niż na
Ubuntu, a subsystem `apx` potrafi dziedziczyć proxy z hosta/podmana):

- **`safe_apt_install`** — wykrywa pakiety bez kandydata instalacji
  (`apt-cache policy`) i pomija je z ostrzeżeniem zamiast wywalać całą
  instalację (np. `libgdk-pixbuf2.0-0` na sid, patrz #124).
- **`install_sdkman`/`update_sdkman`** — czyszczą `http_proxy`/`https_proxy`/
  `HTTP_PROXY`/`HTTPS_PROXY`/`all_proxy`/`ALL_PROXY` na czas instalacji/
  aktualizacji SDKMAN-a, jeśli są ustawione — subsystem `apx` potrafi
  odziedziczyć je z hosta/podmana, przez co SDKMAN/curl próbują łączyć się
  przez proxy, którego subsystem faktycznie nie ma (patrz #125).

### `wsl.sh` — Windows Subsystem for Linux

`in-window` → `wslview` zamiast `xdg-open`/domyślnego z `linux.sh` — WSL nie
ma natywnego `xdg-open`, otwiera przez interop z Windows.

### `redhat.sh` — RHEL/CentOS/Fedora/Rocky/Alma (rodzina yum)

Instalacja `hub` przez `yum`, analogicznie do `debian.sh`.

### `darwin.sh` — macOS (największa warstwa, bo najdalej od Linuksa)

Dwie kategorie zmian:

1. **Aliasy/export bez zmiany zachowania:** `in-window='open'`, `alert` przez
   `osascript`, `ls`/`grep`/`fgrep`/`egrep` z `--color`/`-G` (BSD-owe
   narzędzia macOS inaczej obsługują kolor niż GNU).
2. **Pełne redefinicje funkcji**, bo Linux-owa wersja fizycznie nie może
   zadziałać (brak `/proc`, `swapoff`, `systemd`, `apt`, `dmidecode`,
   `lspci`):
   - `_listening_socket_pairs` — inny sposób odpytania portów niż `ss`.
   - `_hwinfo_check_deps`/`hwinfo_cpu`/`hwinfo_motherboard`/`hwinfo_ram`/
     `hwinfo_gpu` — `system_profiler`/`sysctl` zamiast `dmidecode`/`lspci`/
     `/proc`. Orkiestrator `hwinfo()` w `functions.d/` zostaje wspólny.
   - `detect_display_env` — po prostu zwraca `"darwin"` (macOS nie ma
     X11/Wayland do wykrywania).
   - `reswap`, `who_use_swap`, `turn_async_profiler_on/off`, `start_x`,
     `netconf_diag`, `refresh_apt_gpg_keys` — na macOS **odmawiają
     działania** (`log_warn` + `return 1`) zamiast próbować emulować
     nieistniejący mechanizm Linuksa. To świadoma decyzja: lepiej jawny,
     czytelny błąd niż cicha, błędna emulacja.
3. **Zmienne dla `160_cron.sh`** ([[Fd-160-Cron]]): spool użytkowników w
   `/usr/lib/cron/tabs` (`CRON_SPOOL_DIRS`), brak `/etc/cron.d` i skryptów
   okresowych (`CRON_SYSTEM_DIRS`/`CRON_PERIODIC_DIRS` puste) oraz
   `CRON_DAEMON_CHECK=0` — cron uruchamia launchd na żądanie, więc brak
   procesu `cron` nie oznacza awarii.

## Testy

- `test/unit/test_context_detect.sh` — `detect_context`, `context_chain`,
  `context_is`, `context_package_suffix`, `resolve_vanilla_subsystem`.
- `test/unit/linux/test_vanilla_aliases.sh`,
  `test/unit/linux/test_vanilla_context.sh`,
  `test/unit/linux/test_debian_context.sh`,
  `test/unit/linux/test_wsl_context.sh`,
  `test/unit/linux/test_redhat_context.sh` — per-warstwa, uruchamiane w
  kontenerze Linux (nie potrzebują prawdziwego danego systemu — wykrywanie
  wymuszane przez `CONFIG_CONTEXT_FORCE` / `OS_RELEASE_FILE`).
- macOS-specyficzne redefinicje mają swoje testy w `test/unit/darwin/`
  (uruchamiane tylko na hoście macOS, `--native`).

## Zobacz też

- [[Architektura]] — ogólna architektura repozytorium i pozostałych podsystemów.
