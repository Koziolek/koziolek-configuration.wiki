# Architektura

Repozytorium `koziolek-configuration` to osobista konfiguracja środowiska powłoki:
aliasy bash, funkcje, skróty git, hooki, konfiguracje usług (Docker, Nginx,
Postgres...). Ładowane z `~/.bashrc` przez wskazanie na `main.sh` tego repo.

## Punkt wejścia

`main.sh` robi trzy rzeczy, w tej kolejności:

1. Eksportuje zmienne katalogów: `MAIN_CONFIGURATION_DIR`, `BASH_CONFIGURATION_DIR`,
   `GIT_CONFIGURATION_DIR`, `SERVICES_CONFIGURATION_DIR`, `TMUX_CONFIGURATION_DIR`,
   `CONTEXTS_DIR`.
2. Sourcuje `bash/contexts/detect.sh` i eksportuje `CONFIG_CONTEXT` (patrz
   [[Konteksty]]) — musi się to stać *przed* załadowaniem reszty, bo podsystemy
   git/services/tmux też patrzą na `$CONFIG_CONTEXT`.
3. Wczytuje cztery podsystemy:

```
main.sh
├── bash/main.sh        → cała konfiguracja bash
├── git/main.sh         → aliasy git i funkcje (przez $GIT_FUNCTIONS)
├── services/main.sh    → konfiguracje usług (docker, nginx, postgres...)
└── tmux/main.sh        → konfiguracja tmux
```

**Dlaczego tak:** rozdział na cztery niezależne podsystemy pozwala każdemu z nich
mieć własny cykl życia i własne testy, a jeden wspólny punkt (`CONFIG_CONTEXT`)
eliminuje duplikację wykrywania systemu w każdym z nich osobno.

## Podsystem bash (`bash/`)

`bash/main.sh` ładuje w kolejności:

1. `bash_functions.sh` → `source_directory()` automatycznie ładuje każdy plik
   `bash/functions.d/[0-9][0-9][0-9]_*.sh` alfabetycznie (prefiks trzycyfrowy =
   kolejność ładowania — patrz niżej "Konwencja numeracji").
2. Nazwane pliki: `bash_history`, `bash_misc`, `bash_colors`, `bash_aliases`,
   `bash_exports`, `bash_completion`, `bash_start_window`, `bash_chat`.
3. **`load_contexts`** — nadpisania per-system (patrz [[Konteksty]]).
4. `bash_customs` — nadpisania per-maszyna (lokalne, niewersjonowane).

**Dlaczego ta kolejność:** contexts i customs ładują się na końcu celowo — mają
nadpisywać to, co ustawiła wspólna konfiguracja, nie odwrotnie. Kolejność
"ogólne → specyficzne dla systemu → specyficzne dla maszyny" jest tu regułą
generalną, nie tylko konwencją nazewniczą.

### Konwencja numeracji `functions.d/`

| Prefiks | Odpowiedzialność |
|---|---|
| `000_*` | uruchomienie/inicjalizacja (`resize_to_full` routuje przez `detect_display_env`) |
| `010_*` | logowanie (`log_info`, `log_error`, `log_warn`, `log_man`) |
| `015_*` | prompt PS1 |
| `020_*` | procesy |
| `030_*` | Java |
| `040_*` | helpery Docker |
| `085_*` | tekst |
| `090_*` | obraz |
| `095_*` | różne |
| `096_*` | apt/GPG |
| `100_*` | `get_and_build` (patrz niżej) |
| `110_*` | `git_context` |
| `120_*` | diagnostyka sieci |
| `130_*` | `detect_display_env()` (gnome/sway/wlroots/x11/wayland; `darwin` cieniuje) |
| `140_*` | `hwinfo()` + `run_diagnostic()` (patrz niżej) |
| `150_*` | zarządzanie kluczami sprzętowymi FIDO2/U2F (`fido2_*`) |
| `155_*` | podpisywanie commitów kluczem GPG z karty OpenPGP |
| `156_*` | podpisywanie commitów kluczem SSH `ed25519-sk` (FIDO2 bez apletu OpenPGP) |
| `157_*` | podpisywanie plików JAR kluczem sprzętowym przez PKCS11 (aplet PIV) |
| `158_*` | podpisywanie artefaktów Mavena softwarowym kluczem PGP (Maven Central) |

Numer niski = ładuje się wcześniej = to, na czym inne pliki mogą polegać
(logowanie, kolory). Nowe funkcje dostają numer odpowiadający temu, w jakiej
warstwie leżą, nie kolejności powstania.

### Dlaczego funkcje trzymają wersję Linux, a nie rozgałęzienia `uname`

Kluczowa decyzja architektoniczna: pliki w `functions.d/` trzymają **wersję
Linux** funkcji, bez guardów `if [[ "$(uname -s)" == "Darwin" ]]`. Rozbieżności
per-system rozwiązywane są trzema sposobami, w kolejności preferencji:

1. **Pośrednictwo zmiennej** — funkcja używa `${DOCKER_CLI:-docker}`, a
   `contexts/vanilla.sh` ustawia `DOCKER_CLI=podman`. Funkcja się nie
   rozgałęzia i nie dubluje logiki.
2. **Redefinicja całej funkcji w warstwie kontekstu** — dopiero gdy się nie da
   inaczej (funkcja zależy od `/proc`, `swapoff`, `systemd`, `apt` — rzeczy,
   których macOS w ogóle nie ma). `contexts/darwin.sh` redefiniuje np. `reswap`,
   `who_use_swap`, `turn_async_profiler_*`, `start_x`, `netconf_diag`,
   `refresh_apt_gpg_keys`, `_listening_socket_pairs`, `detect_display_env`,
   oraz (dla hwinfo) `_hwinfo_check_deps`/`hwinfo_cpu`/`hwinfo_motherboard`/
   `hwinfo_ram`/`hwinfo_gpu` (system_profiler/sysctl zamiast dmidecode/lspci/proc).
3. **Przesunięcie wspólnej części wyżej w łańcuchu** — jeśli coś jest wspólne
   dla całej rodziny (np. instalacja `hub` przez apt dotyczy i Ubuntu, i
   Vanilla), ląduje w `contexts/debian.sh`, nie w liściach `ubuntu.sh`/
   `vanilla.sh`.

**Dlaczego to się opłaca:** bez tej reguły każda funkcja obrastałaby
`if uname` w środku, co czyni ją nieczytelną i niemożliwą do przetestowania
niezależnie od hosta. Dzięki wydzieleniu różnic do `contexts/` cały katalog
`functions.d/` można testować pod jednym `uname` (Linux w Dockerze), a testy
macOS-specyficzne żyją osobno w `test/unit/darwin/`.

### System pluginów `get_and_build` (gab)

`get_and_build` robi: `git pull` → wykryj system budowania → zbuduj. Wykrywanie
oparte o pluginy w `bash/functions.d/gab_plugins/` — każdy plik definiuje
`PLUGIN_NAME`, `PLUGIN_DETECT` (plik-marker do wykrycia, np. `pom.xml`) i
`PLUGIN_CMD`. Pluginy ładują się alfabetycznie, wygrywa pierwsze dopasowanie:

`10-maven.sh`, `20-gradle.sh`, `30-mix.sh`, `40-npm.sh`, `50-cargo.sh`.

**Dlaczego pluginy, nie `case`:** dodanie nowego systemu budowania to jeden
nowy plik, zero zmian w istniejącym kodzie — klasyczny open/closed.

### `hwinfo` / `run_diagnostic` (`140_function_diagnostic.sh`)

`hwinfo()` — zrzut konfiguracji sprzętowej (CPU, płyta główna/BIOS, RAM, GPU).
Wersja w `functions.d/` = Linux (`dmidecode`/`lspci`/`/proc`); `darwin.sh`
cieniuje cztery funkcje-liście wersją `system_profiler`/`sysctl`, orkiestrator
`hwinfo()` zostaje wspólny — ten sam wzorzec co `detect_display_env`.

`run_diagnostic()` — uruchamia `pre-analyze.sh` z osobnego, **prywatnego**
repo `fix-comp` (`$WORKSPACE_TOOLS/fix-comp`, klonowanego przez `install_lib -p`
w `bash_customs.sh`), z dowolnego katalogu roboczego — skrypt liczy swoją
lokalizację przez `${BASH_SOURCE[0]}`, nie `$PWD`, więc logi zawsze trafiają do
`fix-comp/logs`.

### Podpisywanie sprzętowe/softwarowe: FIDO2, GPG-karta, SSH-sk, JAR/PKCS11, GPG-sw (`150`–`158`)

Pięć modułów. Cztery pierwsze niezależne od maszyny (klucz prywatny żyje
wyłącznie na urządzeniu, konfiguracja odtwarzalna na dowolnym hoście);
piąty (`158`) to celowy wyjątek — softwarowy fallback na sytuacje, gdy
sprzęt nie obsługuje żadnej z powyższych metod:

- **`150_function_fido2.sh`** — zarządzanie kluczem FIDO2/U2F samym w sobie
  (PIN, enrollment biometrii, wpisy `sudo` w `~/.config/Yubico/u2f_keys`).
  Wykrywanie przez `fido2-token -L` (libfido2), przenośne, dowolna marka.
  Szczegóły: [[Fd-150-Fido2]].
- **`155_function_gpg_card.sh`** — podpisywanie commitów kluczem GPG z karty
  OpenPGP (fingerprint z `gpg --card-status --with-colons`, import klucza
  publicznego, `git config --global` do **stuba** `~/.gitconfig`, nie do
  `git_config.template`). Szczegóły: [[Fd-155-Gpg-Card]].
- **`156_function_ssh_sk_signing.sh`** — podpisywanie commitów kluczem SSH
  `ed25519-sk` z klucza FIDO2 **bez** apletu OpenPGP (np. Thetis BioFP+):
  klucz resident, odtwarzany na nowej maszynie przez `ssh-keygen -K`.
  Szczegóły: [[Fd-156-Ssh-Sk-Signing]].
- **`157_function_jar_signing.sh`** — podpisywanie plików JAR przez
  `jarsigner -storetype PKCS11` (moduł OpenSC), wymaga **apletu PIV** karty
  (X.509 cert + klucz RSA/EC wygenerowany na karcie) — klucze czysto FIDO2
  z `156` **nie** obsłużą tego mechanizmu. Integracja z Mavenem przez
  idempotentny insert oznaczonego bloku do `~/.m2/settings.xml`, bez
  parsowania/przepisywania całego pliku. Szczegóły: [[Fd-157-Jar-Signing]].
- **`158_function_gpg_sw_signing.sh`** — podpisywanie **artefaktów Mavena**
  (`maven-gpg-plugin`, publikacja na Maven Central) softwarowym kluczem
  PGP, dla kluczy bez apletu PIV/OpenPGP (np. czysty FIDO2 — Thetis
  BioFP+ z `156`/`157` **nie** obsłuży żadnej z metod `155`/`157`). Klucz
  leży w zwykłym keyringu `~/.gnupg`, chroniony tylko passphrase — jedyny
  moduł z tej piątki, gdzie klucz prywatny **nie** żyje na osobnym
  urządzeniu. Reużywa wprost helperów manipulacji `~/.m2/settings.xml`
  zdefiniowanych w `157` (inny oznaczony blok/profil — `gpg-sw-signing`
  zamiast `jar-hw-signing`, więc oba współistnieją). Jedno polecenie na
  cały proces: `gpg_sw_setup` (generuj → eksportuj na keyserver → dopnij
  do Mavena). Szczegóły: [[Fd-158-Gpg-Sw-Signing]].

**Dlaczego osobne pliki, nie jeden:** każdy moduł zależy od innego
sprzętu/apletu karty (FIDO2 vs OpenPGP vs PIV) albo — w przypadku `158` —
świadomie od żadnego, i innego narzędzia CLI (`fido2-token` vs `gpg` vs
`ssh-keygen` vs `jarsigner`/`pkcs11-tool`) — dają się włączać niezależnie,
mockować niezależnie w testach, i nie każdy fizyczny klucz obsługuje
wszystkie metody na raz.

## Podsystem git (`git/`)

- `git/aliases` — aliasy git, dołączane przez `[include]` w `git_config.template`.
- `git/templates/git_config.template` — szablon globalnej konfiguracji git,
  renderowany do `~/.gitconfig.generated` (swobodnie nadpisywany przy update
  repo). `~/.gitconfig` to stały stub z `[include]` wskazującym na ten plik,
  tworzony tylko raz — dzięki temu ręczne `git config --global ...` przeżywają
  aktualizacje repo, a repo może swobodnie ewoluować szablon.
- `git/git_functions.sh` — funkcje wywoływane wzorcem `git fun <nazwa>`,
  ładowane z `SUPPRESS_SOURCING=1` żeby uniknąć rekurencyjnego ładowania całej
  konfiguracji bash przy każdym alias-wywołaniu.
- `git/hub_functions.sh` — integracja z GitHub/hub.
- `git/hook/` — wielokrotnego użytku skrypty hooków; `multihooks-template.sh`
  deleguje do katalogów `<hookname>.d/`, `git i` instaluje infrastrukturę
  multi-hook.

### `git vomit` / `git bleeh`

Biorą treść commita z pliku `commit-message.txt` w katalogu roboczym (w
`git/ignores`). Z parametrem: `git vomit "tekst"` wstawia
`<prefiks-brancha> tekst` jako pierwszą linię i commituje. Bez parametru: bierze
istniejącą treść pliku (pusty → błąd), dokleja prefiks jeśli brak. Po udanym
`git ci` plik czyszczony do zera bajtów. `git bleeh` dodatkowo robi
`reset --soft` do bazy i nadpisuje historię wiadomości treścią pliku.
Potwierdzenie `[T/n]` domyślnie wyłączone (`GIT_ASSUME_YES=1` w `git/main.sh`).

**Dlaczego plik, nie argument za każdym razem:** pozwala budować treść commita
iteracyjnie (np. przez skill `prepare-commit`) i zatwierdzić dopiero, gdy
jest gotowa, zamiast wpisywać cały opis w jednej linii terminala.

## Bootstrap pakietów

Osobny skrypt instalacyjny na system w `packages/`, wspólne listy pakietów
per menedżer (`apt_packages.sh`, `brew_packages.sh`, `yum_packages.sh`).

| System | Instalacja | Aktualizacja | Menedżer |
|---|---|---|---|
| Ubuntu / Debian | `initial_packages_ubuntu.sh` | `update_packages_ubuntu.sh` | apt + Docker |
| macOS | `initial_packages_mac.sh` | `update_packages_mac.sh` | Homebrew |
| Vanilla OS 2 | `initial_packages_vanilla.sh` | `update_packages_vanilla.sh` | apt (subsystem `apx`) + podman |
| RedHat/CentOS/Fedora | `initial_packages_redhat.sh` | `update_packages_redhat.sh` | yum + Docker |

**`install.sh`** (root repo) — dispatcher dla `curl … \| bash` na maszynie bez
klonu repo: `ensure_git` → wykrywa kontekst (pobiera `detect.sh` z sieci) →
rozróżnia host vs subsystem Vanilla → klonuje repo → odpala
`initial_packages*.sh`. Musi działać w 100% offline pod
`CONFIG_CONTEXT_FORCE` w testach — dlatego trzyma **celowo zduplikowaną**
kopię mapowania kontekst→skrypt zamiast fetchować ją z `context_package_suffix`:
sam fetch `detect.sh` już wymaga sieci, dalszy fetch byłby zbędnym narzutem na
ścieżce, którą testy celowo omijają.

**`initial_packages.sh`** / **`update_packages.sh`** (root repo) — te same
dispatchery, ale dla repo już sklonowanego: sourcują lokalny `detect.sh` (bez
sieci) i wołają wprost `context_package_suffix()` + `resolve_vanilla_subsystem()`
— tu duplikacja nie ma sensu, bo lokalne sourcowanie nic nie kosztuje.

`packages/prepare_workspace.sh` — wspólna funkcja `prepare_workspace()` (klon
repo do `~/workspace/<projekt>` + symlink `~/.<projekt>`, idempotentna, bez
`pull`), reużywana przez `install.sh` i wszystkie cztery `initial_packages*.sh`.

difftastic instaluje się wszędzie przez `cargo install --locked difftastic` —
bez `--locked` cargo dobiera najnowsze zależności semver, które podbijają
wymóg `rustc` ponad to, co daje `asdf`.

## Testowanie

`test/run.sh` — Docker na Linux (`--native` na macOS omija Dockera). Buduje
obrazy z `test/Dockerfile-unit`/`test/Dockerfile-e2e(-redhat|-vanilla|-certs)`,
deleguje do `test/run-inside.sh`, który odpala `test_*.sh` z `test/unit/`,
`test/integration/` (+ warianty `linux/`/`darwin/`) przez `shunit2`.

Warianty e2e (`--e2e`, `--e2e-local`, `--e2e-redhat`, `--e2e-vanilla`,
`--e2e-certs`) budują obraz z **lokalnym** skryptem (`COPY`, nie `curl` z
GitHuba — testują bieżące, niezacommitowane zmiany) i uruchamiają go w
kontenerze; każdy dostaje nazwę wg wzorca
`KOZIOLEK_CONFIGURATION_<rodzaj>_<TIMESTAMP>` (`TIMESTAMP` liczony raz na
przebieg `test/run.sh`), nie losową nazwę z Dockera. Od #128 wszystkie
żądane warianty e2e odpalane są **równolegle w tle** (helpery `_e2e_start`/
`_e2e_finish`, na kształt testcontainers) zamiast jeden po drugim — każdy
job przechwytuje swój output do pliku tymczasowego, żeby równoległe
`docker build`/`docker run` nie przeplatały się na terminalu; wyniki
odtwarzane po kolei dopiero po zakończeniu wszystkich jobów. Budowanie
obrazów i etap unit/integration zostają sekwencyjne. Szczegóły:
[[Test-Guide]].

CI (`.github/workflows/test.yml`) uruchamia `test/run-inside.sh` **bezpośrednio
na `ubuntu-latest`, bez Dockera** — na push/PR do `master`, tylko
unit+integration (e2e zostaje lokalne/manualne, wymaga Dockera i sieci).

**Ważne przy pisaniu testów:** środowisko CI różni się od `Dockerfile-unit`
(np. `dmidecode`/`lspci` są na `ubuntu-latest` preinstalowane, a w
kontenerze testowym nie) — testy nie mogą zakładać właściwości hosta
domyślnie, muszą je kontrolować jawnie (mocki, wymuszony `PATH`).

## Zobacz też

- [[Konteksty]] — szczegóły systemu wykrywania kontekstu i warstw nadpisań.
