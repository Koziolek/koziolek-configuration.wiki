# `packages/fixes_check.sh`

Wejście dla crona i monitoringu do rejestru napraw (#144, krok 7). **Funkcje
tylko do odczytu**, bez reguł cron — harmonogram wybiera wołający (np.
`cron_add`, [[Fd-160-Cron]]).

```bash
. packages/fixes_check.sh; fixes_check [faza|all] [--only id,…] [--format text|tsv|json]
bash packages/fixes_check.sh [te same argumenty]     # uruchomienie wprost
```

- Domyślnie faza `all`, format `tsv`.
- **Zawsze `run_fixes --check`**: bez `fix_apply`, roota, sieci i pytań (stdin z
  `/dev/null`), `timeout` na każdy fix. Naprawy, w tym `FIX_RISK=high`, zostają
  w `update_*` pod okiem człowieka ([[Pkg-Fixes-Apply]]).
- Kod wyjścia jak `run_fixes --check`: `0` zdrowo, `10` wykryto, `11` nieudane,
  `12` tylko `unknown`/`skipped` (brak danych — nie alarm), `2` błędny argument.
- Wynik na stdout (cron przekierowuje do logu), diagnostyka fixów na stderr.

## Funkcje

- `fixes_check` — raport stanu napraw.
- `fixes_check_dirs` — katalogi rejestru dla bieżącego systemu:
  `commons/fixes.d` plus `packages/<system>/fixes.d`, jeśli istnieje (jak
  `FIXES_DIRS` w `vanilla/update.sh`). Kontekst wykrywa sama przez
  `detect_context`, bo cron nie ma `$CONFIG_CONTEXT`.

Zmienne: `FIXES_DIRS` (nadpisuje wyliczone katalogi), `FIXES_TIMEOUT`,
`FIXES_CONTEXT` / `CONFIG_CONTEXT_FORCE`, `FIX_APT_UPDATE_LOG`.

## Uwaga: `apt-gpg` bez logu

Fix `apt-gpg` ([[Pkg-Gpg-Fix]]) bez logu `apt-get update` daje `unknown`, czyli
kod `12` — brak danych, nie alarm. Log zapisuje `fixes_refresh_apt_log` podczas
`update.sh`.

## Testy

`test/unit/test_fixes_check.sh` — kody 0/10/12/2, brak `fix_apply` (także dla
`high`), filtry fazy i `--only`, format json, uruchomienie wprost i przez
`env -i` (jak cron), składanie katalogów (vanilla ma własny rejestr, ubuntu nie).

## Zobacz też

- [[Pkg-Fixes-Runner]] — kontrakt rejestru i kody wyjścia.
- [[Pkg-Fixes-Apply]] — wołanie ze skryptów aktualizacyjnych.
