# `packages/ubuntu/install.sh`

Instalacja początkowa dla Ubuntu/Debian/WSL — **referencyjna** wersja, którą
[[Pkg-Initial-Redhat]] i [[Pkg-Initial-Vanilla]] jawnie nazywają "mirror"
w swoich komentarzach nagłówkowych.

## Kolejność (funkcja `main` na dole pliku)

```bash
install_initial_packages   # apt update + universe + safe_apt_install (all_packages)
prepare_workspace          # klon repo — patrz Pkg-Prepare-Workspace
install_asdf                # pobiera najnowszy tag z GitHub API, binarka do ~/.local/bin
install_rust_and_difft      # asdf plugin rust -> cargo install --locked difftastic
install_sdkman               # verify_and_run_script -> sdk i java/maven/mvnd
install_apps                # Spotify (repo apt) + 1Password/Steam (.deb bezpośrednio)
install_gh                   # repo apt GitHub CLI (klucz signed-by=)
install_claude                # Claude Code (claude.ai/install.sh przez verify_and_run_script)
install_calibre               # oficjalny instalator binarny calibre
install_git_bug               # git-bug z GitHub Releases, bez sudo (Pkg-Git-Bug)
link_claude_skills            # skille z klaudyna -> ~/.claude/skills (Pkg-Link-Claude-Skills)
install_kubectl              # binarka z dl.k8s.io + weryfikacja sha256
install_docker               # repo apt Docker + grupa docker + install_ctop
prepare_bashrc                # nadpisuje ~/.bashrc szablonem z repo
maybe_restart                  # pyta o restart (grupa docker wymaga relogin/reboot)
```

## Sourcowanie bibliotek

Skrypt zawsze leci z klona repo ([[Install-Sh]] → [[Initial-Packages-Sh]]), więc
biblioteki ładuje zwykłym `source "$COMMONS_DIR/<plik>.sh"`
(`COMMONS_DIR="$SCRIPT_DIR/../commons"`: `apt_packages.sh`,
`verify_and_run_script.sh`, `prepare_workspace.sh`, `link_claude_skills.sh`,
`git_bug.sh`) — bez fallbacku „pobierz z GitHuba”. Samodzielne
`curl … packages/<system>/install.sh | bash` nie jest wspierane.

## Bezpieczeństwo pobieranych binarek

`install_ctop`/`install_kubectl` **nie** instalują na ślepo — pobierają
binarkę **i** oficjalną sumę `sha256sums.txt`/`kubectl.sha256` z tego
samego release'u, weryfikują (`sha256sum -c --status`) i **dopiero po
zgodności** kopiują do `/usr/local/bin`. Niezgodność albo błąd pobrania →
ostrzeżenie i **pominięcie** instalacji (`return 0`), nie przerwanie
całego skryptu.

`install_apps` (Spotify) przypina klucz GPG przez `signed-by=` do
własnego pliku źródła, nie `trusted.gpg.d` — ten sam wzorzec co
[[Fd-096-Apt-Trust]]/[[Pkg-Gpg-Fix]].

## Claude Code i skille

`install_claude` (po `install_gh`) instaluje Claude Code: `curl -fsSL https://claude.ai/install.sh | bash` przez `verify_and_run_script` (brak oficjalnej sumy → zawsze pyta o zgodę; odmowa = ostrzeżenie i `return 0`). Idempotentna
(`command -v claude` / `$HOME/.local/bin/claude`). Zaraz po niej `link_claude_skills` ([[Pkg-Link-Claude-Skills]])
linkuje skille z repo `klaudyna` do `~/.claude/skills`; brak dostępu do
prywatnego repo to ostrzeżenie i pominięcie, nie błąd.

## calibre i git-bug

`install_calibre`: oficjalny instalator binarny
(`wget -nv -O- https://download.calibre-ebook.com/linux-installer.sh | $SUDO sh /dev/stdin`);
idempotentny (`command -v calibre`), błąd = ostrzeżenie, `return 0`.
Przed instalatorem `calibre_install_deps` (`libxcb-cursor0`, [[Pkg-Calibre-Deps]]).
`install_git_bug`: patrz [[Pkg-Git-Bug]].

## Zobacz też

- [[Pkg-Apt-Packages]] — lista pakietów (`all_packages`).
- [[Pkg-Prepare-Workspace]] / [[Pkg-Verify-And-Run-Script]] / [[Pkg-Git-Bug]] — wspólne funkcje.
- [[Pkg-Update-Ubuntu]] — odpowiednik do aktualizacji już zainstalowanego systemu.
- [[Pkg-Initial-Redhat]] / [[Pkg-Initial-Vanilla]] — warianty dla innych systemów.
