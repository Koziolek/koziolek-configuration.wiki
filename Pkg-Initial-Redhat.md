# `packages/redhat/install.sh`

Instalacja początkowa dla rodziny RedHat (RHEL, CentOS, Fedora, Rocky,
Alma) — **mirror** [[Pkg-Initial-Ubuntu]], menedżer pakietów: yum.
Nagłówek pliku wprost wylicza różnice względem wersji Ubuntu:

- **`yum` zamiast `apt-get`**; `epel-release` jako odpowiednik
  `add-apt-repository universe` — **best-effort**: na czystej Fedorze
  `epel-release` nie istnieje jako pakiet (Fedora już ma to, co EPEL
  dokłada na RHEL), `safe_yum_install` to po prostu pomija.
- **`install_apps` pomija Spotify/1Password/Steam** — dystrybuowane jako
  `.deb`/repo apt, brak sensownego odpowiednika 1:1 na yum (instalacja
  ręczna: flatpak / `.rpm`).
- **`install_gh`/`install_docker` używają oficjalnych repo yum** zamiast apt.
- **`install_asdf`/`install_rust_and_difft`/`install_sdkman`/`install_kubectl`
  bez zmian** — te są OS-agnostyczne (curl + binarki/tarball, nie
  menedżer pakietów systemowych).

Biblioteki sourcowane z klona jak w [[Pkg-Initial-Ubuntu]]: własny
`yum_packages.sh` z katalogu `redhat/` (`$SCRIPT_DIR`), reszta z
`commons/` (`$COMMONS_DIR`).

`install_calibre` i `install_git_bug` ([[Pkg-Git-Bug]]) — po `install_claude`,
jak na Ubuntu; przed calibre `calibre_install_deps` (`xcb-util-cursor`, [[Pkg-Calibre-Deps]]).

Zweryfikowane e2e na `rockylinux:9` (`test/e2e/test_initial_packages_redhat.sh`,
patrz [[Test-Guide]]).

## Claude Code i skille

`install_claude` (po `install_gh`) instaluje Claude Code: `curl -fsSL https://claude.ai/install.sh | bash` przez `verify_and_run_script` (brak oficjalnej sumy → zawsze pyta o zgodę; odmowa = ostrzeżenie i `return 0`). Idempotentna
(`command -v claude` / `$HOME/.local/bin/claude`). Zaraz po niej `link_claude_skills` ([[Pkg-Link-Claude-Skills]])
linkuje skille z repo `klaudyna` do `~/.claude/skills`; brak dostępu do
prywatnego repo to ostrzeżenie i pominięcie, nie błąd.

## Zobacz też

- [[Pkg-Initial-Ubuntu]] — wersja referencyjna, ten plik jest jej mirrorem.
- [[Pkg-Yum-Packages]] — lista pakietów.
- [[Pkg-Update-Redhat]] — odpowiednik do aktualizacji.
