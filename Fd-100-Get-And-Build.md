# `bash/functions.d/100_get_and_build.sh`

`get_and_build` (skrót: `gab`) — `git pull` → wykryj system budowania →
zbuduj, dla **jednego** projektu w danym katalogu. System pluginów: dodanie
obsługi nowego systemu budowania to jeden plik w `gab_plugins/`, bez
dotykania tego pliku.

## Użycie

```bash
get_and_build [opcje] [katalog]
  -s, --skip-pull     Pomiń git pull
  -d, --dry-run       Tylko wykryj system, nie buduj
  -l, --list          Wylistuj dostępne pluginy
  -p, --plugin DIR    Użyj alternatywnego katalogu pluginów
  -h, --help          Pomoc
```

## System pluginów (`gab_plugins/`)

Każdy plik `.sh` w `bash/functions.d/gab_plugins/` deklaruje trzy zmienne:

```bash
PLUGIN_NAME="maven"
PLUGIN_DETECT="pom.xml"
PLUGIN_CMD="mvn clean verify jacoco:report"
```

Pluginy ładowane **alfabetycznie**, pierwszy pasujący wygrywa. Aktualne:

| Plugin | Wykrywa | Komenda |
|---|---|---|
| `10-maven.sh` | `pom.xml` | `mvn clean verify jacoco:report` |
| `20-gradle.sh` | `build.gradle` \| `build.gradle.kts` | `gradle clean check` |
| `30-mix.sh` | `mix.exs` | `mix clean && mix test` |
| `40-npm.sh` | `package.json` | `npm ci && npm test` |
| `50-cargo.sh` | `Cargo.toml` | `cargo clean && cargo test` |

`PLUGIN_DETECT` obsługuje **kilka plików** rozdzielonych `|` (tylko
`gradle` z tego korzysta — `build.gradle | build.gradle.kts`) — pierwszy
pasujący plik z listy wystarcza.

Dodanie nowego systemu budowania (przykład z `--help`):

```bash
# plugins/50-sbt.sh
PLUGIN_NAME="sbt"
PLUGIN_DETECT="build.sbt"
PLUGIN_CMD="sbt clean test"
```

## Jak działa środek

Wewnętrzne funkcje `_gab_*` (lokalne, zdefiniowane wewnątrz `get_and_build`,
nie zanieczyszczają globalnej przestrzeni nazw):

1. `_gab_load_plugins` — sourcuje każdy plik z katalogu pluginów **do
   trzech zmiennych globalnych** (`PLUGIN_NAME`/`_DETECT`/`_CMD`),
   resetowanych przed każdym `source`, żeby niekompletny plugin (brakująca
   zmienna) nie odziedziczył wartości po poprzednim; niekompletny plugin —
   `log_warn` i pominięcie, nie przerwanie.
2. `_gab_detect_build_system` — sprawdza istnienie plików `PLUGIN_DETECT`
   w katalogu roboczym, w kolejności załadowanych pluginów.
3. `_gab_do_git_pull` — `git -C katalog pull`, wymaga `.git/` w katalogu.
4. `_gab_do_build` — `cd katalog && eval "$PLUGIN_CMD"`.

`-d`/`--dry-run` zatrzymuje się po kroku detekcji, `-l`/`--list` w ogóle
pomija pull/build i tylko wypisuje tabelę załadowanych pluginów.

## Zobacz też

- [[Fd-030-Java]] — `java_clear`, inny cel (masowe czyszczenie, nie build
  pojedynczego projektu).
