# `packages/commons/fixes_apply.sh`

Wspólny punkt wejścia napraw dla `ubuntu/update.sh`, `vanilla/update.sh` i
`vanilla/install.sh` (#144, krok 6). Sourcowany, nie wykonywany. Zastąpił cztery
wrappery per fix (`repair_broken_dkms_packages`, `refresh_apt_gpg_keys`,
`cleanup_stale_sources`, `fix_sysusers_version_skew`) i ręcznie ustaloną
kolejność: skrypt woła tylko

```bash
apply_fixes <pre-apt|post-update|post-apt>
```

a co i w jakiej kolejności się uruchomi, wynika z rejestru
([[Pkg-Fixes-Runner]]): `FIX_PHASE`, `FIX_CONTEXTS` i numer pliku.

## `apply_fixes`

1. `run_fixes <faza> --check --format tsv` — co wykryto i jakie ryzyko
   (tylko odczyt).
2. Dla `detected` + `FIX_RISK=high` pyta `[y/N]` (domyślnie nie; brak TTY/EOF =
   nie). Fix sam o nic nie pyta — `--allow-high` dostają tylko te, na które
   użytkownik się zgodził. Wiersze raportu idą najpierw do tablicy, żeby `read`
   czytał ze stdin skryptu, a nie z pętli po raporcie.
3. `run_fixes <faza> --only <zatwierdzone> --allow-high` z
   `FIXES_TIMEOUT=900` i `FIXES_SUDO="$SUDO"` (gdy `SUDO` ustawione).
4. Raport TSV tłumaczony na `ok`/`warn`: `[id] w porządku`, `[id] naprawiono`,
   `[id] naprawa nieudana: …`, `[id] pominięto: …`,
   `[id] nie udało się sprawdzić: …` (stan `unknown`).
5. Martwe repozytoria (`#dead_repo`) trafiają do tablicy `REPOS_DEAD`, jeśli
   skrypt ją zadeklarował (do końcowego podsumowania).

**Zawsze `return 0`** — nie przerywa skryptu pod `set -Eeuo pipefail`; wynik
każdej naprawy jest w raporcie.

## `fixes_refresh_apt_log`

Jeden `$SUDO apt-get update` z zapisem do `FIX_APT_UPDATE_LOG` (domyślnie
`~/.cache/koziolek-configuration/apt-update.log`), który eksportuje. Z tego
logu korzysta fix `apt-gpg` ([[Pkg-Gpg-Fix]]) — jego `fix_detect` sam nie woła
`apt-get update`.

## Wymagania wobec skryptu

Przed **wywołaniem** (nie przed `source`): `$SUDO` (`''` = root), funkcje
`ok()`/`warn()`/`info()`; opcjonalnie tablica `REPOS_DEAD` i `FIXES_DIRS`
(domyślnie tylko `commons/fixes.d`; Vanilla ustawia
`$COMMONS_DIR/fixes.d:$SCRIPT_DIR/fixes.d`). `vanilla/install.sh` nie miał tych
helperów, więc dostał proste własne `ok`/`warn`/`info`.

## Kolejność w skryptach

`{ubuntu,vanilla}/update.sh`:

```
fixes_refresh_apt_log
apply_fixes pre-apt
update_apt_packages      # Vanilla: wewnątrz apply_fixes post-update przed full-upgrade
apply_fixes post-apt
```

`vanilla/install.sh`: `apply_fixes post-update` w `install_initial_packages`,
przed `full-upgrade`. Podwójne ręczne wywołanie dkms zniknęło — fix deklaruje
`FIX_PHASE="pre-apt post-apt"`.

## Testy

`test/unit/test_fixes_apply.sh` — syntetyczne fixy w `mktemp`: raport
`ok`/`warn`, zgoda per fix (w tym pytanie czytane ze stdin skryptu),
`REPOS_DEAD`, odporność na `set -Eeuo pipefail` z `trap ERR`,
`fixes_refresh_apt_log`. Testy fixów ([[Pkg-Dkms-Fix]], [[Pkg-Gpg-Fix]],
[[Pkg-Stale-Sources-Fix]], [[Pkg-Sysusers-Fix]]) idą przez `apply_fixes`.

## Zobacz też

- [[Pkg-Fixes-Runner]] — rejestr i `run_fixes`.
- [[Pkg-Fixes-Check]] — wariant tylko-do-odczytu dla crona.
- [[Pkg-Update-Ubuntu]] / [[Pkg-Update-Vanilla]] / [[Pkg-Initial-Vanilla]].
