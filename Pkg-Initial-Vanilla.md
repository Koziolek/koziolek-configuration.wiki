# `packages/initial_packages_vanilla.sh`

Instalacja początkowa dla Vanilla OS 2 ("Orchid" i nowsze) — **musi lecieć
wewnątrz subsystemu `apx`**, nie na hoście.

## Gdzie to leci

Vanilla OS jest **immutable** (ABRoot) — na hoście nie ma `sudo`, `/usr` i
`/etc` bazy są tylko do odczytu, a `apt` żyje w subsystemie `apx`
(kontener podman, obraz debianowy):

```bash
vso shell            # albo:  apx enter
bash initial_packages_vanilla.sh
```

## Guard: subsystem, nie immutable host

Skrypt **odmawia działania** na hoście — sprawdza `/run/.containerenv`
albo zmienną `$container` (Docker ustawia ją sam w testach e2e; Podman
tego nie robi natywnie, stąd oba warunki):

```bash
if [ ! -f /run/.containerenv ] && [ -z "${container:-}" ]; then
    echo "❌ musi lecieć WEWNĄTRZ subsystemu apx..."
    exit 1
fi
```

## Różnice względem Ubuntu (z nagłówka pliku)

- Baza to **Debian sid**, nie Ubuntu → **brak** `add-apt-repository
  universe` (wszystko jest już w `main`).
- Silnik kontenerów: **`podman` + `podman-compose`** zamiast Dockera
  (natywne dla Vanilli, rootless, bez grupy `docker`, bez systemd w
  kontenerze) — `install_podman_compose` zamiast `install_docker`.
- **Brak** `systemctl start/enable`, `usermod -aG docker`, `reboot`.
- Po `git clone`: **`migrate_gitconfig`** uruchamia
  `git/migrate_gitconfig.sh` z repo (patrz [[Git-Migrate-Gitconfig]]) —
  model include `~/.gitconfig` nie migruje się sam, a stary symlink psuł
  `git config`.
- **Steam pominięty** — rootless kontener bez przekazania GPU/i386 nie ma
  sensu; na Vanilli to zadanie dla flatpaka na **hoście**
  (`com.valvesoftware.Steam`), nie tego skryptu.

Wspólna lista pakietów apt: [[Pkg-Apt-Packages]] — **ta sama** co Ubuntu,
bo kontener `apx` jest debianowy.

`install_podman_compose` na końcu wypisuje wskazówkę o
`systemctl --user enable --now podman.socket` + `DOCKER_HOST` (dla
narzędzi po API Dockera, np. `ctop`) — kontekst `vanilla`
([[Konteksty|Contexts]]) ustawia to automatycznie w powłoce.

## Zobacz też

- [[Pkg-Initial-Ubuntu]] — wersja referencyjna, mirror z różnicami wyżej.
- [[Git-Migrate-Gitconfig]] — wołane przez `migrate_gitconfig` po klonie.
- [[Konteksty|Contexts]] — `vanilla.sh`, `DOCKER_HOST`/`DOCKER_CLI=podman`.
- [[Pkg-Update-Vanilla]] — odpowiednik do aktualizacji.
