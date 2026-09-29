# `bash/functions.d/096_function_apt_trust.sh`

Jedna funkcja: `refresh_apt_gpg_keys` — naprawia błędy `NO_PUBKEY` i
wygasłe klucze GPG repozytoriów `apt`, bez ryzyka zaufania kluczowi dla
**wszystkich** repozytoriów naraz. Wersja apt (Debian/Ubuntu/Vanilla);
macOS odmawia w `contexts/darwin.sh` (`apt` nie istnieje) — patrz
[[Konteksty]].

> Nazwa pliku celowo bez „gpg" (inaczej niż do 2026: `096_apt_gpg.sh`) —
> mimo że funkcja woła `gpg` pod spodem, to zupełnie inna domena niż
> klaster [[Fd-155-Git-Signing]]/[[Fd-157-Maven-Signing]] niżej: zaufanie
> kluczy repozytoriów apt, nie tożsamość/podpis. Stara nazwa sugerowała
> mylnie przynależność do tamtej grupy.

## `refresh_apt_gpg_keys`

Krok po kroku:

1. **Usuwa wygasłe klucze** — skanuje `/etc/apt/keyrings/imported-*.gpg`
   (`gpg --show-keys | grep '[expired]'`), kasuje trafione, żeby dało się
   je pobrać na nowo.
2. Odpala `apt-get update`, przechwytuje **cały** output do analizy
   (`|| true` — niezerowy kod wyjścia `apt-get update` przy błędach kluczy
   jest oczekiwany, nie ma przerywać funkcji).
3. **Wykrywa martwe repozytoria** (błędy `404`/brak pliku Release) —
   wypisuje jako listę do ręcznego usunięcia z
   `/etc/apt/sources.list.d/`, **nie** usuwa ich automatycznie.
4. **Paruje brakujące klucze z URL-em repo**, które ich zażądało
   (parsowanie linii `GPG error` z regexem łapiącym `NO_PUBKEY` +
   poprzedzający URL) — potrzebne w kroku 6, żeby przypiąć klucz tylko do
   *tego* repo.
5. Dla każdego brakującego klucza: pobiera go z `hkps://keyserver.ubuntu.com`
   do **tymczasowego, izolowanego keyringu** (`--no-default-keyring
   --keyring $tmp`), pokazuje fingerprint (`log_man`) i **pyta o
   potwierdzenie** (`are_you_sure`, patrz [[Fd-015-Prompt]]) przed
   zaimportowaniem — żadny klucz nie trafia do systemu bez jawnej zgody.
6. Zaakceptowany klucz eksportuje do `/etc/apt/keyrings/imported-<key>.gpg`
   i **przypina go do konkretnego pliku źródła** przez `signed-by=` w
   linii `deb` (sed na pasującym `sources.list`/`sources.list.d/*.list`) —
   **celowo nie** `trusted.gpg.d`, bo to zaufałoby kluczowi dla **każdego**
   repozytorium apt na maszynie, nie tylko tego jednego. Jeśli plik źródła
   już ma `signed-by=` (przypięty do innego klucza) — pomija, nie nadpisuje.
   Jeśli **żaden** plik źródła nie pasuje do hosta klucza (dopasowanie po
   `grep host sources.list*`) — klucz i tak zostaje zapisany w
   `/etc/apt/keyrings/`, ale bez podpięcia; funkcja tylko ostrzega
   (`log_warn`: "Nie znaleziono pliku źródła... dowiąż ręcznie") i liczy
   przypadek w `$unbound`, licząc się z tym, że `apt` nadal będzie zgłaszał
   `NO_PUBKEY` dla tego repo — to **nie** jest błąd funkcji (`failed`
   zostaje niezmienione, wynik zwrotny to nadal sukces, jeśli inne klucze
   się udały).
7. Jeśli cokolwiek naprawiono — ponowny `apt-get -qq update` na koniec.

Funkcja jest **interaktywna** (wymaga potwierdzenia per klucz) i
**idempotentna** w tym sensie, że powtórne uruchomienie na już naprawionym
systemie po prostu zgłosi "Brak problemów z kluczami GPG".

## Zobacz też

- [[Fd-015-Prompt]] — `are_you_sure`, potwierdzenie importu klucza.
- [[Konteksty]] — cieniowanie na macOS (`apt` niedostępne).
