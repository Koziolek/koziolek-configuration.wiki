# `bash/functions.d/030_function_java.sh`

Trzy funkcje pomocnicze do pracy z JVM/projektami Java — profiler async,
sprzątanie buildów.

## Funkcje

### `turn_async_profiler_on` / `turn_async_profiler_off`

Ustawiają/cofają flagi jądra Linux wymagane przez [async-profiler](https://github.com/async-profiler/async-profiler)
do profilowania JVM bez roota per-proces:

```bash
# on:
echo 1 > /proc/sys/kernel/perf_event_paranoid
echo 0 > /proc/sys/kernel/kptr_restrict
# off (przywrócenie bezpieczniejszych domyślnych):
echo 4 > /proc/sys/kernel/perf_event_paranoid
echo 1 > /proc/sys/kernel/kptr_restrict
```

Przez `make_me_sudo`/`unmake_me_sudo` (patrz [[Fd-020-Process]]) — zapis do
`/proc/sys/kernel/*` wymaga roota. Wersja Linux; macOS odmawia w
`contexts/darwin.sh` (`/proc/sys/kernel` nie istnieje) — patrz
[[Konteksty|Contexts]].

### `java_clear [KATALOG]`

Rekurencyjnie czyści build (`mvn clean` / `gradle clean`) we wszystkich
projektach pod `KATALOG` (domyślnie `.`). Wykrywanie przez `fdfind`
(pakiet `fd-find`, **wymagany jawnie** — brak → `log_error` + `return 1`,
nie próba fallbacku na `find`):

- `pom.xml` → `mvn clean` w katalogu pliku.
- `build.gradle`/`build.gradle.kts` → `./gradlew clean`, jeśli jest
  wrapper w tym katalogu, inaczej gołe `gradle clean`.

Różni się od `get_and_build`/`gab` ([[Fd-100-Get-And-Build]]): `gab`
buduje **jeden** projekt (ten w bieżącym/wskazanym katalogu) po `git
pull`; `java_clear` czyści **wszystkie** projekty Maven/Gradle znalezione
rekurencyjnie pod danym katalogiem, bez budowania.

## Zobacz też

- [[Fd-020-Process]] — `make_me_sudo`/`unmake_me_sudo`.
- [[Konteksty|Contexts]] — cieniowanie `turn_async_profiler_*` na macOS.
- [[Fd-100-Get-And-Build]] — `get_and_build`, inny cel (build pojedynczego
  projektu po pull, nie masowe czyszczenie).
