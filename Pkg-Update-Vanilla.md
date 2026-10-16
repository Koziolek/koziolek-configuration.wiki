# `packages/vanilla/update.sh`

Aktualizacja dla Vanilla OS 2 — leci **wewnątrz subsystemu `apx`**, tak
samo jak [[Pkg-Initial-Vanilla]] (`vso shell` / `apx enter` przed
uruchomieniem; na immutable hoście `apt` nie działa).

Nagłówek pliku wylicza różnice względem [[Pkg-Update-Ubuntu]]:

- **`podman` + `podman-compose`** zamiast Dockera (`check_podman`/
  `update_podman_compose`).
- **`full-upgrade`** zamiast `install --only-upgrade <lista>` (sid jest
  rolling), zawsze poprzedzony `fix_sysusers_version_skew`
  (`packages/vanilla/sysusers_fix.sh`, patrz [[Pkg-Initial-Vanilla]]).
- **`cleanup_stale_sources`** — usuwa martwe źródła apt (np. `docker.list`
  z suite `orchid`, który zwraca 404), **tylko jeśli** Docker i tak nie
  jest zainstalowany (bo Vanilla używa podmana — nikt nie potrzebuje
  repozytorium Dockera, a martwy wpis tylko zaśmieca `apt-get update`
  ostrzeżeniami).
- Reszta (`asdf`, `difft`, `gh`, `kubectl`, klucze GPG przez
  [[Pkg-Gpg-Fix]]) — **identyczna** jak w wersji Ubuntu, bo kontener `apx`
  jest debianowy.
- **`update_sdkman`** — wyjątek od powyższego: czyści zmienne proxy
  (`http_proxy`/`https_proxy`/`HTTP_PROXY`/`HTTPS_PROXY`/`all_proxy`/
  `ALL_PROXY`) na czas aktualizacji SDKMAN-a, jeśli są ustawione —
  subsystem `apx` potrafi odziedziczyć je z hosta/podmana, przez co
  SDKMAN/curl próbują łączyć się przez proxy, którego subsystem faktycznie
  nie ma (patrz #125, ta sama poprawka co w [[Pkg-Initial-Vanilla]]).
- **`update_claude`** — ostatni krok, po `update_sdkman`: `claude update`, identycznie jak w
  [[Pkg-Update-Ubuntu]] (patrz sekcja „Claude Code” niżej).
- **`update_calibre`, `update_git_bug`** ([[Pkg-Git-Bug]]) — ostatnie kroki,
  jak w [[Pkg-Update-Ubuntu]]; `repair_broken_dkms_packages`
  ([[Pkg-Dkms-Fix]]) przed i po aktualizacji pakietów apt.
- **`safe_apt_install`** — jak w [[Pkg-Initial-Vanilla]]: pomija pakiety
  bez kandydata instalacji na Debian sid z ostrzeżeniem zamiast przerywać
  całą aktualizację (patrz #124).

## Claude Code

`update_claude` (na końcu, po SDKMAN): `claude update`. Brak `claude` →
tylko ostrzeżenie (instalacja należy do `*/install.sh`), błąd
aktualizacji → ostrzeżenie, nie przerywa skryptu.

## Zobacz też

- [[Pkg-Initial-Vanilla]] — instalacja początkowa, ten sam guard subsystem/host.
- [[Pkg-Gpg-Fix]] — `refresh_apt_gpg_keys`, wspólna z [[Pkg-Update-Ubuntu]].
- [[Pkg-Update-Ubuntu]] — wersja referencyjna, ten plik jest jej wariantem.
