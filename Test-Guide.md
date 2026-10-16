# `test/` — przewodnik uruchamiania testów

Nie jedna strona na plik testowy (dziesiątki `test_*.sh` to sama
infrastruktura testowa, nie publiczne API repo) — tu tylko przewodnik jak
uruchamiać i jak jest to poukładane. Szczegóły poszczególnych modułów są
opisane przy okazji stron ich funkcji (sekcja "Testy" na każdej stronie
`Fd-*`/`Git-*`/itd.).

## Uruchamianie

```bash
./test/run.sh               # unit + integration (Docker na Linux, --native na macOS)
./test/run.sh --native      # bezpośrednio na hoście, bez Dockera
./test/run.sh --e2e         # + ubuntu/install.sh w Ubuntu 24.04 (wolne)
./test/run.sh --e2e-local   # e2e z lokalnym projektem podpiętym jako volume
./test/run.sh --e2e-redhat  # + redhat/install.sh w rockylinux:9 (wolne)
./test/run.sh --e2e-vanilla # + vanilla/install.sh w debian:sid (wolne)
./test/run.sh --e2e-certs   # + prawdziwy JDK+openssl (TLS/cacerts, wolne)
./test/run.sh --all         # wszystko powyżej naraz
./test/run.sh --filter <wzorzec>  # tylko pliki pasujące do wzorca (unit/integration)
./test/run.sh --rebuild     # wymusza przebudowanie obrazów Docker
```

Każdy etap (unit, każdy `--e2e-*`) przechwytuje swój kod wyjścia przez
`cmd || X_EXIT=$?`, **nie** `cmd; X_EXIT=$?` — pod `set -e` niezerowy
status prostego polecenia przerwałby cały skrypt w miejscu wystąpienia,
zanim linia z `X_EXIT=$?` w ogóle by się wykonała, więc kolejne etapy i
finalne podsumowanie nigdy by nie odpaliły po jakimkolwiek wcześniejszym
fail-u (historyczny bug, naprawiony — patrz commit "nie przerywaj
test/run.sh przy fail wcześniejszego etapu").

Od #128 żądane warianty `--e2e-*` odpalają się **równolegle w tle**, nie
jeden po drugim: helper `_e2e_start` startuje każdy wariant (build+run+
weryfikacja kontenera) w tle od razu, przechwytując cały jego output do
pliku tymczasowego (`$RESULTS_DIR/.e2e-parallel-<klucz>.log`) — równoległe
`docker build`/`docker run` przeplatałyby output na terminalu bez tego.
Dopiero gdy wszystkie żądane warianty zostaną odpalone, `_e2e_finish`
czeka po kolei na każdy z nich, odtwarza jego log i mapuje kod wyjścia na
dotychczasowe zmienne `E2E*_EXIT`. Budowanie obrazów i etap unit/
integration zostają sekwencyjne.

## Nazwy kontenerów

Kontenery Docker uruchamiane przez `test/run.sh` i `test/e2e/*.sh` mają
nazwy wg wzorca `KOZIOLEK_CONFIGURATION_<rodzaj>_<TIMESTAMP>` (`unit`,
`e2e`, `e2e-local`, `e2e-redhat`, `e2e-vanilla`, `e2e-certs`) — nie
losowe nazwy z Dockera. `TIMESTAMP` liczony raz na wywołanie `test/run.sh`
(wspólny dla wszystkich kontenerów z jednego przebiegu), z fallbackiem na
własny w każdym skrypcie `test/e2e/*.sh`, gdy uruchamiany samodzielnie.

## Struktura

- `test/unit/` — testy jednostkowe (`shunit2`), warianty per-OS w
  `linux/`/`darwin/` (uruchamiane zależnie od `uname -s`).
- `test/integration/` — testy integracyjne (ładowanie `bash/main.sh`,
  aliasy git, itd.), ten sam podział `linux/`/`darwin/`.
- `test/integration/certs/` — `test_sdkman_jdk_certs.sh`, uruchamiany
  przez `--e2e-certs` w dedykowanym obrazie z prawdziwym JDK.
- `test/e2e/` — orkiestracja Dockera dla `packages/*/install.sh` (pliki testów
  zachowały nazwy `test_initial_packages_*.sh`)
  (buduje obraz z **lokalnym** skryptem, `COPY` nie `curl` z GitHuba —
  testuje bieżące, niezacommitowane zmiany), analizuje log wyjściowy
  zamiast `shunit2`.
- `test/results/` — wyniki (logi) każdego przebiegu.

## Konwencja mockowania binarek

Dwa wzorce współistnieją:

1. **Mock shell-funkcji** — redefinicja funkcji bash w teście
   (`_fido2_all_devices() { echo "..."; }`), gdy testowana logika sama
   woła inną funkcję powłoki z tego samego repo.
2. **Mock binarki w PATH** — plik wykonywalny podrzucony do tymczasowego
   katalogu dopisanego na początek `$PATH`, gdy testowana funkcja woła
   zewnętrzne narzędzie CLI (`keytool`, `gpg`, `ssh-keygen`, `jarsigner`,
   `pkcs11-tool`...). Mock loguje otrzymane argumenty do pliku
   (`$MOCK_STATE/calls`) — testy asercją sprawdzają **jak** funkcja
   wywołała narzędzie (np. że `-storepass` nigdy nie trafia do argv), nie
   tylko wynik końcowy.

Obie konwencje widać obok siebie w testach modułów podpisywania
sprzętowego ([[Fd-155-Git-Signing]], [[Fd-157-Maven-Signing]]) i w
[[Services-Functions]]
(`test/unit/test_services_functions.sh`, mock `keytool`).

## Język komunikatów w testach

Komunikaty zależą od `MESSAGES_LANG`/`LANG` ([[Fd-005-Messages]]), więc testy
asertujące polskie teksty ustawiają na górze `export MESSAGES_LANG=pl` —
inaczej wynik zależałby od `LANG` maszyny (np. en_US na macOS). Testy
mockujące `log_*` widzą „klucz argumenty” zamiast tekstu, a
`test/unit/test_messages.sh` pilnuje kompletności i zgodności placeholderów
`pl`/`en`.

## CI

`.github/workflows/test.yml` — unit + integration na push/PR do `master`,
**bez Dockera** (bezpośrednio na `ubuntu-latest`) — środowisko CI różni
się od `Dockerfile-unit` (np. `dmidecode`/`lspci` są na `ubuntu-latest`
preinstalowane, w kontenerze testowym nie), więc testy nie mogą zakładać
właściwości hosta domyślnie. `--e2e-*` zostaje lokalne/manualne — wymaga
Dockera i sieci.

## Zobacz też

- [[Architektura]] — ogólny opis `test/run.sh` w kontekście
  całego repo.
