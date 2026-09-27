# `bash/bash_functions.sh`

Pierwszy plik ładowany przez `bash/main.sh` (patrz
[[Architektura|Architecture]]) — definiuje rdzeń mechanizmu ładowania reszty
konfiguracji (`source_directory`, `source_if_exists`) oraz kilka
samodzielnych funkcji narzędziowych. Na końcu **sam sourcuje**
`functions.d/` (`source_directory "$BASH_CONFIGURATION_DIR/functions.d/"`)
— więc wszystkie funkcje z `bash/functions.d/*.sh` (patrz strony pod
"bash/functions.d/" w [[Home]]) są dostępne już po załadowaniu tego jednego
pliku, zanim `bash/main.sh` zdąży dojść do reszty nazwanych plików.

## Funkcje

### `source_if_exists FILE [DIRECTORY]`

Sourcuje `<DIRECTORY>/<FILE>.sh`, jeśli plik istnieje; `DIRECTORY`
domyślnie `$BASH_CONFIGURATION_DIR`. Brak pliku → `log_warn`, nie błąd —
pozwala repo działać nawet gdy jakiś opcjonalny moduł nie jest obecny.
Wołane m.in. przez `configurate_services` do doczytania `ssl_setup`/
`key_setup` (patrz [[Services-Functions]]).

### `source_directory DIR`

Sourcuje **wszystkie** pliki `[0-9][0-9][0-9]_*.sh` z `DIR` w kolejności
alfabetycznej (stąd trzycyfrowy prefiks numeryczny = kolejność ładowania w
`functions.d/`). Błąd pojedynczego pliku (`source "$file" || ...`) loguje
przez `__log_or_echo_error` i **kontynuuje** z resztą plików, zamiast
przerwać całe ładowanie powłoki na jednym zepsutym module.

### `__log_or_echo_error` (prywatna)

Helper używany przez `source_directory`, zanim `functions.d/010_function_log.sh`
(definiujący `log_error`) zdąży się załadować — sprawdza `declare -F
log_error`, a jeśli jeszcze nie istnieje, spada na gołe `echo` z kolorem.
Rozwiązuje problem "kura czy jajko": `source_directory` sama ładuje plik
definiujący `log_error`, więc nie może bezwarunkowo na niego liczyć.

### `parse_git_branch`

Nazwa bieżącej gałęzi git w formacie do PS1 (` (nazwa-gałęzi)` albo `
(HEAD detached at abc123)`). Używana **tylko** do prompta — do logiki
używaj `git_current_branch` z [[Git-Functions]], nie tej funkcji (komentarz
w kodzie wprost to zaznacza).

### `check_workspace`

Sprawdza, czy katalogi `WORKSPACE`/`WORKSPACE_TOOLS`/`SERVICES_DATA`/
`POSTGRES_DATA`/`NGINX_DATA` są ustawione i istnieją (tworzy brakujące
przez `mkdir -p`), i czy `DOCKER_COMPOSE` jest ustawione (tylko gdy
faktycznie jest zainstalowany `docker`/`podman` — inaczej ostrzeżenie
byłoby mylące na maszynie bez kontenerów).

### `update_asdf`

Porównuje zainstalowaną wersję `asdf` (`$HOME/.local/bin/asdf`) z
najnowszym tagiem release na GitHubie (`api.github.com/repos/asdf-vm/asdf`),
i jeśli się różnią — pobiera i podmienia binarkę. Mapuje `uname -m` na
nazewnictwo archiwów asdf (`x86_64→amd64`, `arm64`/`aarch64→arm64`).

### `reload_config`

Przeładowuje całą konfigurację powłoki bez restartu terminala —
`unset BASH_FUNCTIONS_LOADED` (żeby nieudane sourcowanie uczciwie
zostawiło stan "nie załadowano", zamiast mylącego `=1` z poprzedniej,
nieaktualnej sesji), `export SUPPRESS_SOURCING=0` (żeby odziedziczone
`SUPPRESS_SOURCING=1`, np. z `git fun`, nie zablokowało ponownego
ładowania), potem sourcuje `$MAIN_CONFIGURATION_DIR/main.sh`. Alias:
`rc` (`bash/bash_aliases.sh`).

### `bash_customs_usage`

Wypisuje pełną ściągawkę dostępnych funkcji pogrupowaną tematycznie
(Powłoka, Procesy, Logowanie, Docker, Tekst, Obrazy, Java, FIDO2/U2F...) —
najszybszy sposób na `--help` całego repo z samej powłoki, bez
przeglądania kodu.

## Zobacz też

- [[Architektura|Architecture]] — gdzie `bash_functions.sh` mieści się w
  kolejności ładowania `bash/main.sh`.
- [[Git-Functions]] — `git_current_branch` (właściwa funkcja do logiki,
  nie `parse_git_branch`).
