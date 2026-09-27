# `packages/update_packages_vanilla.sh`

Aktualizacja dla Vanilla OS 2 — leci **wewnątrz subsystemu `apx`**, tak
samo jak [[Pkg-Initial-Vanilla]] (`vso shell` / `apx enter` przed
uruchomieniem; na immutable hoście `apt` nie działa).

Nagłówek pliku wylicza różnice względem [[Pkg-Update-Ubuntu]]:

- **`podman` + `podman-compose`** zamiast Dockera (`check_podman`/
  `update_podman_compose`).
- **`cleanup_stale_sources`** — usuwa martwe źródła apt (np. `docker.list`
  z suite `orchid`, który zwraca 404), **tylko jeśli** Docker i tak nie
  jest zainstalowany (bo Vanilla używa podmana — nikt nie potrzebuje
  repozytorium Dockera, a martwy wpis tylko zaśmieca `apt-get update`
  ostrzeżeniami).
- Reszta (`asdf`, `difft`, `sdkman`, `gh`, `kubectl`, klucze GPG przez
  [[Pkg-Gpg-Fix]]) — **identyczna** jak w wersji Ubuntu, bo kontener `apx`
  jest debianowy.

## Zobacz też

- [[Pkg-Initial-Vanilla]] — instalacja początkowa, ten sam guard subsystem/host.
- [[Pkg-Gpg-Fix]] — `refresh_apt_gpg_keys`, wspólna z [[Pkg-Update-Ubuntu]].
- [[Pkg-Update-Ubuntu]] — wersja referencyjna, ten plik jest jej wariantem.
