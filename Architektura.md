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
| `005_*` | komunikaty wielojęzyczne (`messages_lang`/`messages_load`/`messages_ensure_loaded`, tablice z `bash/messages/` — [[Fd-005-Messages]]) |
| `010_*` | logowanie (`log_info`, `log_error`, `log_warn`, `log_man`) |
| `015_*` | prompt PS1 |
| `020_*` | procesy |
| `030_*` | Java |
| `040_*` | helpery Docker |
| `085_*` | tekst |
| `090_*` | obraz |
| `095_*` | różne |
| `096_*` | zaufanie kluczy repo apt (`refresh_apt_gpg_keys`) — inna domena niż `15X` niżej |
| `100_*` | `get_and_build` (patrz niżej) |
| `110_*` | `git_context` |
| `120_*` | diagnostyka sieci |
| `130_*` | `detect_display_env()` (gnome/sway/wlroots/x11/wayland; `darwin` cieniuje) |
| `140_*` | `hwinfo()` + `run_diagnostic()` (patrz niżej) |
| `150_*` | zarządzanie kluczami sprzętowymi FIDO2/U2F (`fido2_*`) |
| `155_*` | podpisywanie commitów: GPG-karta (OpenPGP) + SSH-sk (FIDO2 bez OpenPGP), dwa backendy |
| `157_*` | podpisywanie artefaktów Mavena: JAR/PKCS11 (aplet PIV) + GPG software (Maven Central), dwa backendy |
| `160_*` | konfiguracja crontaba: `cron_list`/`cron_add`/`cron_remove`/`cron_edit` ([[Fd-160-Cron]]) |

Numer niski = ładuje się wcześniej = to, na czym inne pliki mogą polegać
(logowanie, kolory). Nowe funkcje dostają numer odpowiadający temu, w jakiej
warstwie leżą, nie kolejności powstania.

### Komunikaty (i18n)

Teksty logów nie siedzą w kodzie: żyją w `bash/messages/messages.<LANG>.sh`
(bazowy `pl`, nakładka `en`) jako pięć tablic asocjacyjnych, po jednej na
poziom (`MSG_DEBUG`/`INFO`/`WARN`/`ERROR`/`MAN`), a `log_<poziom> klucz
args…` składa z nich komunikat. Pierwszy argument niebędący kluczem to tekst
dosłowny, więc stare wywołania działały bez zmian w trakcie migracji (dziś
zmigrowane są wszystkie pliki z `log_*`). Język: `MESSAGES_LANG` > `LC_ALL` >
`LC_MESSAGES` > `LANG`; ładowanie leniwe, bez kosztu przy starcie powłoki.
Szczegóły: [[Fd-005-Messages]].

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

### Podpisywanie sprzętowe/softwarowe: FIDO2, git, Maven (`150`, `155`, `157`)

Trzy pliki, pogrupowane wg **celu** (co podpisujesz), nie wg sprzętu —
do 2026-09 był to klaster sześciu plików (`096`, `150`, `155`, `156`,
`157`, `158`) pogrupowanych wg backendu (GPG-karta osobno od SSH-sk,
JAR/PKCS11 osobno od GPG software), mimo że w obu przypadkach to
alternatywne sposoby osiągnięcia tego samego celu. `155` i `157` trzymają
dziś po **trzy** backendy w jednym pliku, w osobnych sekcjach — GPG
software (klucz na dysku, bez sprzętu) doszedł jako trzecia opcja w obu
plikach, gdy pierwsze dwie (sprzętowe) się nie dają:

- **`150_function_fido2.sh`** — zarządzanie kluczem FIDO2/U2F samym w sobie
  (PIN, enrollment biometrii, wpisy `sudo` w `~/.config/Yubico/u2f_keys`).
  Wykrywanie przez `fido2-token -L` (libfido2), przenośne, dowolna marka.
  Niezależne od maszyny (klucz prywatny żyje wyłącznie na urządzeniu).
  Szczegóły: [[Fd-150-Fido2]].
- **`155_function_git_signing.sh`** — podpisywanie **commitów git**, trzy
  backendy: **GPG-karta** (fingerprint z `gpg --card-status --with-colons`,
  import klucza publicznego, `git config --global` do **stuba**
  `~/.gitconfig`, nie do `git_config.template`), **SSH-sk** (klucz
  `ed25519-sk` **resident** na urządzeniu FIDO2 bez apletu OpenPGP, np.
  Thetis BioFP+, odtwarzany na nowej maszynie przez `ssh-keygen -K`) i
  **GPG software** (`gpg_sw_git_*` — klucz z `gpg_sw_generate` w `157`,
  leży w zwykłym keyringu `~/.gnupg`, chroniony tylko passphrase; jedyny
  backend tego pliku, gdzie klucz prywatny **nie** żyje na osobnym
  urządzeniu). `gpg_git_setup`/`ssh_sk_git_setup`/`gpg_sw_git_setup`
  wzajemnie się nadpisują (`gpg.format`/`user.signingkey`), aktywna jedna
  metoda naraz. Szczegóły: [[Fd-155-Git-Signing]].
- **`157_function_maven_signing.sh`** — podpisywanie **artefaktów Mavena**,
  trzy backendy: **JAR/PKCS11** (`jarsigner -storetype PKCS11` przez moduł
  OpenSC, wymaga **apletu PIV** karty — X.509 cert + klucz RSA/EC
  wygenerowany na karcie; klucze czysto FIDO2 **nie** obsłużą tego
  mechanizmu), **JAR software** (`jar_sw_*` — self-signed klucz w zwykłym
  keystore JKS, `keytool`/`jarsigner` bez `-storepass`/`-keypass` w argv,
  dla maszyn bez apletu PIV; `jar_verify` weryfikuje niezależnie od
  backendu) i **GPG software** (`gpg_sw_*`/`gpg_maven_*` — `maven-gpg-plugin`,
  publikacja na Maven Central, klucz w zwykłym keyringu `~/.gnupg`, ten
  sam klucz co `gpg_sw_git_setup` w `155`). Wszystkie trzy backendy dzielą
  helpery manipulacji `~/.m2/settings.xml` (`_maven_settings_*`) —
  idempotentny insert oznaczonego bloku, różny profil (`jar-hw-signing` /
  `jar-sw-signing` / `gpg-sw-signing`), bez parsowania/przepisywania
  całego pliku. Merge dwóch dawnych plików (`157`+`158`) usunął ukrytą
  zależność międzyplikową: dawny `158` polegał po cichu na tym, że `157`
  ładuje się wcześniej alfabetycznie (`source_directory()`), żeby mieć
  dostęp do tych helperów. Szczegóły: [[Fd-157-Maven-Signing]].

**Dlaczego trzy pliki, nie sześć:** grupowanie wg celu (podpis commita
vs podpis artefaktu Mavena) czytelniejsze niż wg backendu — kto szuka
"jak podpisać commit" trafia w jedno miejsce niezależnie od posiadanego
sprzętu, zamiast zgadywać, czy jego klucz to `155` czy `156`. Wewnątrz
pliku sekcje pozostają rozdzielone (różne narzędzia CLI: `gpg` vs
`ssh-keygen`, `jarsigner`/`pkcs11-tool` vs `gpg`/`curl`) — merge nie
znaciera bare-metal różnic w wymaganiach sprzętowych, tylko usuwa
sztuczny podział plikowy tam, gdzie logika i tak w końcu się styka
(wspólne helpery `~/.m2/settings.xml`, wzajemne nadpisywanie
`gpg.format`).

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

Osobny katalog na system w `packages/` — `ubuntu/`, `vanilla/`, `redhat/`,
`mac/`, każdy z `install.sh` i `update.sh` — plus `packages/commons/` na rzeczy
współdzielone. Zasada: plik używany przez jeden system leży w jego katalogu
(`redhat/yum_packages.sh`, `mac/brew_packages.sh`, `vanilla/fixes.d/`),
używany przez więcej niż jeden — w `commons/` (`apt_packages.sh`,
`prepare_workspace.sh`, `verify_and_run_script.sh`, `link_claude_skills.sh`,
`git_bug.sh`, `calibre_deps.sh`, `fixes_runner.sh`, `fixes_apply.sh`, `fixes.d/`). Fix dotyczący
jednego systemu idzie do `packages/<system>/fixes.d/`, współdzielony do
`commons/fixes.d/`.

| System | Instalacja | Aktualizacja | Menedżer |
|---|---|---|---|
| Ubuntu / Debian | `packages/ubuntu/install.sh` | `packages/ubuntu/update.sh` | apt + Docker |
| macOS | `packages/mac/install.sh` | `packages/mac/update.sh` | Homebrew |
| Vanilla OS 2 | `packages/vanilla/install.sh` | `packages/vanilla/update.sh` | apt (subsystem `apx`) + podman |
| RedHat/CentOS/Fedora | `packages/redhat/install.sh` | `packages/redhat/update.sh` | yum + Docker |

**`install.sh`** (root repo) — bootstrap dla `curl … \| bash` na maszynie bez
klonu repo. Robi tylko: `ensure_git` → klon repo do
`~/workspace/<projekt>` + symlink `~/.<projekt>` → `initial_packages.sh` z
klona. Własnej logiki wyboru systemu nie ma — robi to dispatcher z klona,
więc mapowanie kontekst → skrypt istnieje w jednym miejscu.

**`initial_packages.sh`** / **`update_packages.sh`** (root repo) —
dispatchery: sourcują lokalny `detect.sh` (bez sieci) i wołają wprost
`context_package_suffix()` + `resolve_vanilla_subsystem()`, po czym `exec`
`packages/<sufiks>/install.sh|update.sh`.

Skrypty `*/install.sh` zawsze lecą z klona repo, więc biblioteki sourcują
zwykłym `source "$COMMONS_DIR/<plik>.sh"` — bez fallbacku „pobierz z GitHuba”.

`packages/commons/prepare_workspace.sh` — wspólna funkcja `prepare_workspace()`
(klon repo do `~/workspace/<projekt>` + symlink `~/.<projekt>`, idempotentna,
bez `pull`), reużywana przez wszystkie cztery `*/install.sh`.

difftastic instaluje się wszędzie przez `cargo install --locked difftastic` —
bez `--locked` cargo dobiera najnowsze zależności semver, które podbijają
wymóg `rustc` ponad to, co daje `asdf`.

### Naprawy systemowe (`fixes.d`, #144)

Naprawy stanu apt/dpkg to rejestr `packages/commons/fixes.d/` (1 fix = 1 plik;
fixy jednego systemu w `packages/<system>/fixes.d/`) z runnerem `run_fixes` —
każdy fix w osobnym procesie, stany `ok/na/detected/fixed/failed/skipped/unknown`,
tryb `--check` bez roota i sieci. Szczegóły: [[Pkg-Fixes-Runner]].

- Fixy: `dkms` ([[Pkg-Dkms-Fix]]), `apt-gpg` ([[Pkg-Gpg-Fix]]), `stale-sources`
  ([[Pkg-Stale-Sources-Fix]], Vanilla, `FIX_RISK=high`), `sysusers`
  ([[Pkg-Sysusers-Fix]], Vanilla).
- Skrypty `install.sh`/`update.sh` wołają `apply_fixes <faza>`
  ([[Pkg-Fixes-Apply]]): kolejność i zakres wynikają z `FIX_PHASE`/`FIX_CONTEXTS`
  i numeru pliku, zgodę na `high` zbiera jedno miejsce.
- Cron/monitoring: `fixes_check` ([[Pkg-Fixes-Check]]) — tylko `--check`, kody
  0/10/11/12; reguł cron repo nie ustawia.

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
