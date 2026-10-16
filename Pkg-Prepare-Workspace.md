# `packages/commons/prepare_workspace.sh`

Jedna funkcja: `prepare_workspace` — klonuje repo konfiguracji do
`~/workspace/<projekt>` i podpina symlink `~/.<projekt>`. Wspólna dla
czterech `packages/{ubuntu,mac,vanilla,redhat}/install.sh`. Sourcowana
(funkcja, nie wykonywana bezpośrednio). Root-owy `install.sh` ma własny,
minimalny klon inline (patrz [[Install-Sh]]) — nie sourcuje tego pliku.

```bash
prepare_workspace
```

**Idempotentna, bez `pull`**: jeśli `~/workspace/<projekt>` **już
istnieje**, funkcja nic nie robi — żadnego `git pull`, żadnej próby
synchronizacji. Lokalne, niezacommitowane zmiany użytkownika w repo są
**nietykalne**. Klon dzieje się tylko raz, przy pierwszym uruchomieniu na
danej maszynie.

Wymaga `$PROJECT_NAME` ustawionego przez wołający skrypt (`:?` w
`${PROJECT_NAME:?...}` — twardy błąd, jeśli brak). Adres klona: `https://github.com/Koziolek/${PROJECT_NAME}.git`
domyślnie, override przez `$PROJECT_CLONE_URL` — **HTTPS**, nie SSH, bo
świeża maszyna (główny przypadek użycia tej funkcji) zwykle nie ma jeszcze
skonfigurowanego klucza SSH do GitHuba.

## Zobacz też

- [[Pkg-Initial-Ubuntu]] / [[Pkg-Initial-Mac]] / [[Pkg-Initial-Vanilla]] /
  [[Pkg-Initial-Redhat]] — konsumenci.
- [[Install-Sh]] — własny, minimalny klon inline (to samo, bez `pull`).
