# `packages/commons/fixes.d/020_apt_gpg.sh`

Fix `apt-gpg` — wersja **nieinteraktywna** naprawy kluczy GPG apt, którą dla
powłoki (interaktywnej, z `are_you_sure`/`log_*`) robi [[Fd-096-Apt-Trust]].
Wspólna dla [[Pkg-Update-Ubuntu]] i [[Pkg-Update-Vanilla]] (kontener Vanilla
jest debianowy). Dawniej `refresh_apt_gpg_keys` w `gpg_fix.sh`; teraz fix w
rejestrze ([[Pkg-Fixes-Runner]]).

`FIX_ID=apt-gpg`, `FIX_PHASE=pre-apt`, `FIX_CONTEXTS=debian`,
`FIX_NEEDS_ROOT=1`, `FIX_RISK=low`.

## Wykrywanie (`fix_detect`)

**Nie woła `apt-get update`** (tylko odczyt, bez sieci). Dowody:

- log ostatniego `apt-get update` (`FIX_APT_UPDATE_LOG`, domyślnie
  `~/.cache/koziolek-configuration/apt-update.log`, ważny 7 dni) — `NO_PUBKEY`;
- wygasłe pliki `imported-*.gpg` (offline, `gpg --with-colons`).

Bez logu i bez wygasłych kluczy stan to `unknown`, nie `ok` (brak dowodu
zdrowia). Log zapisuje `fixes_refresh_apt_log` ([[Pkg-Fixes-Apply]]) tuż przed
`apply_fixes pre-apt`. Martwe repozytoria (404) idą przez `fix_note_dead_repo`
(`#dead_repo` w raporcie → `REPOS_DEAD`) i **nie zmieniają stanu**.

## Naprawa (`fix_apply`)

Ten sam algorytm co [[Fd-096-Apt-Trust]]: usuwa wygasłe zaimportowane klucze,
paruje brakujące klucze z URL-em repo, które ich zażądało, pobiera z
`hkps://keyserver.ubuntu.com` do izolowanego tymczasowego keyringu i
**przypina każdy do konkretnego pliku źródła** przez `signed-by=` — nigdy
`trusted.gpg.d` (to zaufałoby kluczowi dla **wszystkich** repozytoriów apt na
maszynie). Różnica: **bez** `are_you_sure` — kontekst bootstrapu jest
jednorazowy i nieinteraktywny.

Przesłonięcia (testy): `FIX_APT_KEYRINGS_DIR`, `FIX_APT_SOURCES_LIST`,
`FIX_APT_SOURCES_DIR`, `FIX_APT_KEYSERVER`, `FIX_APT_UPDATE_LOG`.

## Dwie implementacje

Decyzja z #144: zostają dwie — powłokowa (`096_function_apt_trust.sh`,
interaktywna, i18n) i ta bootstrapowa (bez pytań). Różnią się UX i
zależnościami; **zmiana algorytmu wymaga poprawki w obu.**

## Testy

`test/unit/test_gpg_fix.sh` (przez `apply_fixes`, mocki w ograniczonym `PATH`).

## Zobacz też

- [[Fd-096-Apt-Trust]] — interaktywna wersja tej samej logiki, dla powłoki.
- [[Pkg-Fixes-Apply]] / [[Pkg-Fixes-Check]] — wołanie ze skryptów i z crona.
- [[Pkg-Update-Ubuntu]] / [[Pkg-Update-Vanilla]] — konsumenci.
