# `packages/commons/gpg_fix.sh`

Jedna funkcja: `refresh_apt_gpg_keys` — wersja **nieinteraktywna** tej
samej naprawy kluczy GPG apt, którą dla powłoki (interaktywnej, z
`are_you_sure`/`log_*`) robi [[Fd-096-Apt-Trust]]. Wspólna dla
[[Pkg-Update-Ubuntu]] i [[Pkg-Update-Vanilla]] (kontener Vanilla jest
debianowy). Docelowo przechodzi do rejestru napraw ([[Pkg-Fixes-Runner]],
krok 5 z #144); na razie wołana wprost.

Ten plik **loguje i importuje bez pytania** — kontekst bootstrapu
pakietów jest jednorazowy, nieinteraktywny skrypt uruchamiany raz podczas
aktualizacji, nie sesja powłoki, więc pytanie o potwierdzenie per klucz
(jak w [[Fd-096-Apt-Trust]]) nie pasuje do tego kontekstu.

## Zależności od wołającego

Ten plik **nie** definiuje `$SUDO`, `ok()`/`warn()`/`info()` ani tablicy
`REPOS_DEAD` — wymaga ich zdefiniowanych **przed wywołaniem** funkcji
(nie przed samym `source`) przez skrypt wołający. [[Pkg-Update-Ubuntu]] i
[[Pkg-Update-Vanilla]] definiują je same, [[Pkg-Gpg-Fix]] tylko je
konsumuje.

## Mechanizm

Identyczny algorytm co `refresh_apt_gpg_keys` w [[Fd-096-Apt-Trust]]: usuwa
wygasłe zaimportowane klucze, wykrywa martwe repozytoria (404) do tablicy
`REPOS_DEAD`, paruje brakujące klucze z URL-em repo, które ich zażądało,
pobiera z `hkps://keyserver.ubuntu.com` do izolowanego tymczasowego
keyringu i **przypina każdy do konkretnego pliku źródła** przez
`signed-by=` — nigdy `trusted.gpg.d` (to zaufałoby kluczowi dla
**wszystkich** repozytoriów apt na maszynie).

**Różnica względem `refresh_apt_gpg_keys` z [[Fd-096-Apt-Trust]]**: tu
**bez** `are_you_sure` przed importem — klucz importowany od razu po
pobraniu z keyservera, bez pytania o zgodę.

## Zobacz też

- [[Fd-096-Apt-Trust]] — interaktywna wersja tej samej logiki, dla powłoki.
- [[Pkg-Update-Ubuntu]] / [[Pkg-Update-Vanilla]] — konsumenci.
