# `bash/functions.d/160_cron.sh`

Wygodna konfiguracja crontaba bez ręcznego `crontab -e`. Wszystkie
komunikaty idą przez `log_*` jako klucze `cron.*` ([[Fd-005-Messages]]).

## Zasada nadrzędna: cudzych zadań tylko czytamy

`cron_list` pokazuje zadania innych użytkowników i systemu, **ale
`cron_add`/`cron_remove`/`cron_edit` działają wyłącznie na własnym
crontabie** — nigdy `crontab -u`. Pilnują tego `testNeverCallsCrontabWithUserFlag`
(mock rejestruje argumenty) oraz test na źródle pliku.

## Funkcje

| Funkcja | Opis |
|---|---|
| `cron_list [-o]` | własny crontab (zadania numerowane) + zadania innych użytkowników i systemu, do których jest dostęp; `-o` = tylko własne |
| `cron_add [-n nazwa] [--no-log] <harmonogram> <polecenie…>` | idempotentne dopisanie wpisu |
| `cron_remove <nr\|wzorzec>` | usunięcie jednego wpisu z własnego crontaba |
| `cron_edit` | edycja w `$VISUAL`/`$EDITOR` z walidacją składni przed zapisem |
| `cron_schedule <opis>` | tłumaczy opis na składnię cron (stdout), kod 1 gdy nie rozumie |

### `cron_list`

Źródła cudzych zadań (tylko odczyt): spoole użytkowników, `/etc/crontab`,
`/etc/cron.d/*` oraz same nazwy skryptów z `cron.hourly|daily|weekly|monthly`.
Własny spool jest pomijany (widać go wyżej). Źródła bez prawa odczytu są
zliczane w komunikacie `Pominięto źródła bez dostępu do odczytu: N`
(np. Debianowy `/var/spool/cron/crontabs` dla zwykłego użytkownika);
`CRON_USE_SUDO=1` włącza próbę `sudo -n cat`.

### `cron_add`

- Wpis trafia do **oznaczonego bloku** `# koziolek-cron:BEGIN` …
  `# koziolek-cron:END` (z `SHELL=/bin/bash` i `PATH=`); reszta crontaba
  zostaje nietknięta — ten sam styl co blok XML w
  [[Fd-157-Maven-Signing]]. `PATH` bloku: `$CRON_PATH` albo
  `~/.local/bin:/usr/local/bin:/usr/bin:/bin`.
- Idempotentne: identyczna linia nie jest dopisywana drugi raz.
- Wyjście zadania → `${CRON_LOG_DIR:-~/.cache/cron}/<nazwa>.log`
  (`>> … 2>&1`); nazwa domyślnie z polecenia, `-n` ją zmienia (dozwolone
  `A-Za-z0-9._-`), `--no-log` pomija przekierowanie.
- `%` w poleceniu jest escapowany (`\%`) — cron traktuje go jak nową linię.
- Ostrzega (`cron.no_daemon`), gdy nie działa demon cron — to nie błąd.

### `cron_remove`

Numer jak w `cron_list` albo fragment linii. Wzorzec pasujący do kilku
wpisów kończy się błędem z ich listą (podaj numer). Blok bez zadań znika w
całości; pusty crontab jest usuwany (`crontab -r`).

### `cron_edit`

Zapisuje kopię crontaba do pliku tymczasowego, otwiera edytor, waliduje każdą
linię (komentarz, zmienna `X=…`, `@makro`, 5 pól z kontrolą zakresów,
nazwy miesięcy/dni) i dopiero wtedy instaluje. Błędy → pytanie o ponowną
edycję; bez terminala albo przy `CRON_ASSUME_YES=1` → przerwanie bez zmian.

### `cron_schedule`

Przyjmuje gotowy harmonogram (5 pól lub `@makro`, walidowany) albo opis:

| Opis | Wynik |
|---|---|
| `co 5 min` / `every 5 minutes` | `*/5 * * * *` |
| `co godzinę` / `hourly` | `0 * * * *` |
| `co 2 godziny` | `0 */2 * * *` |
| `codziennie o 03:00` / `daily at 03:00` | `0 3 * * *` |
| `w poniedziałek o 08:00` / `on monday at 08:00` | `0 8 * * 1` |
| `co tydzień` / `weekly` | `0 0 * * 0` |
| `co miesiąc o 6:00` | `0 6 1 * *` |
| `przy starcie` / `at boot` | `@reboot` |

## Różnice per-system

Bez `uname` w kodzie — przez zmienne (nadpisywane w `contexts/<system>.sh`):

| Zmienna | Domyślnie (Linux) | macOS (`darwin.sh`) |
|---|---|---|
| `CRON_SPOOL_DIRS` | `/var/spool/cron/crontabs /var/spool/cron` | `/usr/lib/cron/tabs` |
| `CRON_SYSTEM_FILES` | `/etc/crontab` | — |
| `CRON_SYSTEM_DIRS` | `/etc/cron.d` | puste |
| `CRON_PERIODIC_DIRS` | `/etc/cron.{hourly,daily,weekly,monthly}` | puste |
| `CRON_DAEMON_CHECK` | `1` | `0` (cron uruchamia launchd na żądanie) |

Subsystem `apx` na Vanilla OS nie ma demona cron — `cron_add` zadziała, ale
ostrzeże, że wpisy się nie wykonają (alternatywa: timery `systemd --user`).
Nie ma backendu `launchd`.

## Testy

`test/unit/test_cron.sh` — mock `crontab` na pliku (nic nie dotyka
prawdziwego crontaba): tłumaczenie harmonogramów i walidacja zakresów,
blok/idempotencja/escapowanie `%`, usuwanie, edycja z walidacją, listowanie
cudzych źródeł, brak `crontab -u`.

## Zobacz też

- [[Ex-Cron]] — przykłady.
- [[Konteksty]] — zmienne `CRON_*` w `darwin.sh`.
- [[Fd-005-Messages]] — komunikaty `cron.*`.
