# Przykład: dodanie nowego systemu budowania do `get_and_build`

Cel: `get_and_build`/`gab` (patrz [[Fd-100-Get-And-Build]]) wykrywa i
buduje projekty w nowym systemie budowania (np. `sbt` dla Scali), bez
zmian w samej funkcji `get_and_build`.

## 1. Sprawdź, co już jest

```bash
get_and_build --list
```

Wypisuje tabelę aktualnie załadowanych pluginów (`bash/functions.d/gab_plugins/`):
`maven`, `gradle`, `mix`, `npm`, `cargo`.

## 2. Stwórz plik pluginu

```bash
cat > ~/.koziolek-configuration/bash/functions.d/gab_plugins/60-sbt.sh <<'EOF'
PLUGIN_NAME="sbt"
PLUGIN_DETECT="build.sbt"
PLUGIN_CMD="sbt clean test"
EOF
```

Trzy zmienne, obowiązkowe:

- `PLUGIN_NAME` — nazwa wyświetlana w `--list`/logach.
- `PLUGIN_DETECT` — plik, którego obecność w katalogu oznacza ten system.
  Kilka wariantów rozdzielonych `|` (jak w `gradle`:
  `"build.gradle | build.gradle.kts"`) — pierwszy pasujący wystarcza.
- `PLUGIN_CMD` — komenda budowania, wykonywana przez `eval` w katalogu
  projektu.

Prefiks numeryczny (`60-`) kontroluje kolejność ładowania — pluginy
sprawdzane są alfabetycznie, **pierwszy pasujący wygrywa**. Wyższy numer
= sprawdzany później (niższy priorytet przy ewentualnej kolizji
detekcji).

## 3. Sprawdź, że plugin się ładuje

```bash
get_and_build --list
# -> tabela powinna teraz zawierać "sbt | build.sbt | sbt clean test"
```

## 4. Użyj

```bash
cd ~/workspace/projekt-scala
get_and_build --dry-run
# -> "Wykryto: sbt (dry-run, nie buduję)"

get_and_build
# -> git pull, potem `sbt clean test`
```

## Zobacz też

- [[Fd-100-Get-And-Build]] — pełna dokumentacja mechanizmu i istniejących pluginów.
