# `packages/vanilla/install.sh`

Instalacja początkowa dla Vanilla OS 2 ("Orchid" i nowsze) — **musi lecieć
wewnątrz subsystemu `apx`**, nie na hoście.

## Gdzie to leci

Vanilla OS jest **immutable** (ABRoot) — na hoście nie ma `sudo`, `/usr` i
`/etc` bazy są tylko do odczytu, a `apt` żyje w subsystemie `apx`
(kontener podman, obraz debianowy):

```bash
vso shell            # albo:  apx enter
bash packages/vanilla/install.sh   # albo ./initial_packages.sh z korzenia repo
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
- **`full-upgrade`** zamiast listy pakietów: sid jest rolling, a częściowy
  upgrade zostawiał stare biblioteki przy nowych binarkach (htop vs
  `libunwind8`). Poprzedza go `apply_fixes post-update` ([[Pkg-Fixes-Apply]]) —
  fix `sysusers` z `packages/vanilla/fixes.d/010_sysusers.sh` (nowszy
  `systemd-sysusers` przez `dpkg -i`, zanim postinst `pcscd` padnie na `u!`;
  [[Pkg-Sysusers-Fix]]). Fix jest tylko Vanilli, więc leży w jej katalogu;
  `install.sh` ustawia `FIXES_DIRS` i ma własne helpery `ok`/`warn`/`info`.
- **Steam pominięty** — rootless kontener bez przekazania GPU/i386 nie ma
  sensu; na Vanilli to zadanie dla flatpaka na **hoście**
  (`com.valvesoftware.Steam`), nie tego skryptu.

Wspólna lista pakietów apt: [[Pkg-Apt-Packages]] — **ta sama** co Ubuntu,
bo kontener `apx` jest debianowy.

## Dwie poprawki swoiste dla tego skryptu (baza Debian sid + subsystem `apx`)

- **`safe_apt_install`** — Debian sid ma inny zestaw kandydatów pakietów
  niż Ubuntu (trwające transformacje nazw, np. `libgdk-pixbuf2.0-0`);
  funkcja sprawdza `apt-cache policy` przed instalacją i **pomija** pakiet
  bez kandydata z ostrzeżeniem, zamiast wywalać całą instalację przez
  jeden brakujący pakiet (patrz #124).
- **`install_sdkman`** — subsystem `apx` (kontener podman) potrafi mieć w
  środowisku `http_proxy`/`https_proxy`/`HTTP_PROXY`/`HTTPS_PROXY`/
  `all_proxy`/`ALL_PROXY` odziedziczone z hosta/podmana, poza kontrolą tego
  repo. SDKMAN/curl honorują te zmienne automatycznie i próbują łączyć się
  przez proxy, którego subsystem faktycznie nie ma — funkcja czyści je na
  czas instalacji SDKMAN-a, odwracalnie (patrz #125).

`install_podman_compose` na końcu wypisuje wskazówkę o
`systemctl --user enable --now podman.socket` + `DOCKER_HOST` (dla
narzędzi po API Dockera, np. `ctop`) — kontekst `vanilla`
([[Konteksty]]) ustawia to automatycznie w powłoce.

## Claude Code i skille

`install_claude` (po `install_gh`) instaluje Claude Code: `curl -fsSL https://claude.ai/install.sh | bash` przez `verify_and_run_script` (brak oficjalnej sumy → zawsze pyta o zgodę; odmowa = ostrzeżenie i `return 0`). Idempotentna
(`command -v claude` / `$HOME/.local/bin/claude`). Zaraz po niej `link_claude_skills` ([[Pkg-Link-Claude-Skills]])
linkuje skille z repo `klaudyna` do `~/.claude/skills`; brak dostępu do
prywatnego repo to ostrzeżenie i pominięcie, nie błąd.

## calibre i git-bug

`install_calibre` (oficjalny instalator binarny, jak w [[Pkg-Initial-Ubuntu]])
i `install_git_bug` ([[Pkg-Git-Bug]]) — po `install_claude`. Przed instalatorem calibre
`calibre_install_deps` ([[Pkg-Calibre-Deps]]): `libxcb-cursor0` — na Vanilli nie ma go w standardzie.

## Zobacz też

- [[Pkg-Initial-Ubuntu]] — wersja referencyjna, mirror z różnicami wyżej.
- [[Konteksty]] — `vanilla.sh`, `DOCKER_HOST`/`DOCKER_CLI=podman`.
- [[Pkg-Update-Vanilla]] — odpowiednik do aktualizacji.
