# `packages/commons/fixes_runner.sh` + `fixes.d/`

Rejestr napraw systemowych apt/dpkg i runner `run_fixes` (#144, „obszar A”).
Zastępuje doraźne funkcje dopisywane po jednej na problem (`dkms`, `sysusers`,
klucze GPG) jednym kontraktem: **wykryj osobno, napraw osobno, zraportuj
jednolicie** — tak, żeby ten sam kod mógł zasilać monitoring bez
false-positive.

Stan: gotowe (kroki 1–7 z 7, issue zamknięte). Wszystkie dawne naprawy są
fixami w rejestrze, a skrypty `install.sh`/`update.sh` wołają je jednym
`apply_fixes <faza>` ([[Pkg-Fixes-Apply]]); wejście dla crona to
`fixes_check` ([[Pkg-Fixes-Check]]).

## Fixy w rejestrze

| Plik | `FIX_ID` | Fazy | Konteksty | Ryzyko | Opis |
|---|---|---|---|---|---|
| `commons/fixes.d/010_dkms.sh` | `dkms` | `pre-apt post-apt` | `debian` | low | [[Pkg-Dkms-Fix]] |
| `commons/fixes.d/020_apt_gpg.sh` | `apt-gpg` | `pre-apt` | `debian` | low | [[Pkg-Gpg-Fix]] |
| `vanilla/fixes.d/005_stale_sources.sh` | `stale-sources` | `pre-apt` | `vanilla` | **high** | [[Pkg-Stale-Sources-Fix]] |
| `vanilla/fixes.d/010_sysusers.sh` | `sysusers` | `post-update` | `vanilla` | low | [[Pkg-Sysusers-Fix]] |

Kolejność w obrębie fazy wynika z numeru pliku (`NNN`) — np. w `pre-apt`:
`stale-sources` (005) → `dkms` (010) → `apt-gpg` (020), więc martwe
`docker.list` znika, zanim `apt-gpg` zrobi swój przebieg.

## Rejestr

1 fix = 1 plik `NNN_nazwa.sh` w `packages/commons/fixes.d/` (naprawa jednego
systemu — w `packages/<system>/fixes.d/`; dodatkowe katalogi przez `FIXES_DIRS`,
rozdzielone `:`). Plik **niczego nie wykonuje przy source'owaniu** — deklaruje
metadane i funkcje. Pełny kontrakt: `packages/commons/fixes.d/README.md`.

| Zmienna | Znaczenie |
|---|---|
| `FIX_ID` | stabilny identyfikator (`[a-z0-9][a-z0-9_-]*`), po nim parsuje monitoring |
| `FIX_DESC` | jedna linia opisu |
| `FIX_PHASE` | `pre-apt` / `post-update` / `post-apt` (można kilka) |
| `FIX_CONTEXTS` | `all` albo nazwy z łańcucha kontekstów ([[Konteksty]]), np. `debian` |
| `FIX_NEEDS_ROOT` | `0` / `1` |
| `FIX_RISK` | `low` / `high` (`high` tylko z `--allow-high`, nigdy z crona) |

Funkcje: `fix_detect` (**tylko odczyt**, bez sieci i `sudo`; kod `0` = wykryto,
`1` = zdrowo, `2` = nie dotyczy, inny/timeout = `unknown`), `fix_apply`
(naprawa, root przez `$SUDO`, bez pytań), opcjonalnie `fix_verify`. Helpery:
`fix_log`, `fix_detail`, `fix_note_dead_repo`.

## Runner

```bash
run_fixes <faza|all> [--check] [--only id,…] [--format text|tsv|json] [--allow-high] [--strict]
```

- Każda funkcja fixa leci w **osobnym procesie** `bash` (`timeout`, stdin z
  `/dev/null`, bez dziedziczenia `set -e`/`-u`/`trap ERR` wołającego) — jeden
  fix nie przerywa reszty, a fix nie może czekać na `read`.
- `$SUDO` w `fix_detect` i przy `--check` to `fix_denied` — wykrywanie nie
  potrafi użyć roota. Przy apply prefiks roota to: root, `sudo -n`, albo
  `FIXES_SUDO` (`''` = jesteśmy rootem, `none` = brak roota → `skipped`).
- Stany: `ok` / `na` / `detected` / `fixed` / `failed` / `skipped` /
  `unknown`. `detected` i `failed` wyłącznie z dodatniego dowodu (np. `iF` w
  `dpkg-query`); brak danych to `unknown`, nigdy `detected`.
- Kody `run_fixes`: `0` / `10` (`--check`: wykryto) / `11` (apply: nieudane) /
  `12` (tylko `unknown`/`skipped`). Bez `--check` i bez `--strict` zawsze `0`,
  więc nie przerwie skryptu pod `set -e`.
- Raport `fixes-report v1`: TSV (nagłówek `#fixes-report v1`, wiersze
  `fix_id state phase risk detail`) albo JSON Lines; martwe repozytoria jako
  `#dead_repo`.
- Zmienne: `FIXES_DIRS`, `FIXES_CONTEXT` (nadpisanie kontekstu),
  `FIXES_TIMEOUT` (domyślnie 120 s), `FIXES_SUDO`.

`fixes_lint [katalog…]` waliduje rejestr: komplet metadanych, unikalne
`FIX_ID`, heurystyka „`fix_detect` nie woła `sudo`/`curl`/`apt-get`/`rm`”.

## Wołanie ze skryptów i z crona

- `install.sh`/`update.sh`: `apply_fixes <faza>` — [[Pkg-Fixes-Apply]]
  (check → zgoda `[y/N]` dla `high` → naprawa → raport `ok`/`warn`).
- Cron/monitoring: `fixes_check` — [[Pkg-Fixes-Check]]. Z crona wyłącznie
  `--check` (bez roota i sieci, stały kod wyjścia 0/10/11/12, tani no-op przy
  zdrowym stanie); `apply` zostaje w `update_*` pod okiem człowieka, a
  `FIX_RISK=high` nigdy z crona. Reguł cron repo nie ustawia — harmonogram
  wybiera użytkownik ([[Fd-160-Cron]]).

## Testy

- `test/unit/test_fixes_runner.sh` — syntetyczne fixy w `mktemp`, w tym
  `exit 1`/`false`/`kill` pod `set -Eeuo pipefail`, timeout, kody wyjścia,
  formaty raportu.
- `test/unit/test_fixes_registry.sh` — lint rejestrów repo i syntetycznych.
- `test/unit/test_fixes_apply.sh`, `test/unit/test_fixes_check.sh` — wejścia
  opisane w [[Pkg-Fixes-Apply]] i [[Pkg-Fixes-Check]]; testy poszczególnych
  fixów na stronach fixów.

## Zobacz też

- [[Pkg-Fixes-Apply]] — wołanie ze skryptów instalacyjnych i aktualizacyjnych.
- [[Pkg-Fixes-Check]] — wejście dla crona/monitoringu.
- [[Pkg-Dkms-Fix]], [[Pkg-Gpg-Fix]], [[Pkg-Stale-Sources-Fix]],
  [[Pkg-Sysusers-Fix]] — poszczególne fixy.
- [[Pkg-Update-Ubuntu]] / [[Pkg-Update-Vanilla]] / [[Pkg-Initial-Vanilla]] —
  konsumenci (`apply_fixes <faza>`).
- [[Architektura]] — sekcja „Bootstrap pakietów”.
