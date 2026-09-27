# `packages/initial_packages_redhat.sh`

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

Ten sam wzorzec "lokalnie-albo-z-GitHuba" dla zależnych plików
(`yum_packages.sh`, `verify_and_run_script.sh`, `prepare_workspace.sh`) co
w [[Pkg-Initial-Ubuntu]].

Zweryfikowane e2e na `rockylinux:9` (`test/e2e/test_initial_packages_redhat.sh`,
patrz [[Test-Guide]]).

## Zobacz też

- [[Pkg-Initial-Ubuntu]] — wersja referencyjna, ten plik jest jej mirrorem.
- [[Pkg-Yum-Packages]] — lista pakietów.
- [[Pkg-Update-Redhat]] — odpowiednik do aktualizacji.
