# `packages/initial_packages_ubuntu.sh`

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
install_kubectl              # binarka z dl.k8s.io + weryfikacja sha256
install_docker               # repo apt Docker + grupa docker + install_ctop
prepare_bashrc                # nadpisuje ~/.bashrc szablonem z repo
maybe_restart                  # pyta o restart (grupa docker wymaga relogin/reboot)
```

## Lokalnie-albo-z-GitHuba

Skrypt musi działać zarówno po `git clone` (uruchomiony lokalnie), jak i
przez `curl ... | bash` (gdzie `${BASH_SOURCE[0]}` jest puste — nie ma
lokalnego pliku, do którego można się odnieść). Trzy zależne pliki
(`apt_packages.sh`, `verify_and_run_script.sh`, `prepare_workspace.sh`)
sprawdzają, czy istnieją lokalnie względem `$SCRIPT_DIR`; jeśli nie —
pobierają tę samą treść z `raw.githubusercontent.com` do pliku
tymczasowego i sourcują stamtąd. Ten sam wzorzec powtórzony w
[[Pkg-Initial-Redhat]] i [[Pkg-Initial-Vanilla]].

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

## Zobacz też

- [[Pkg-Apt-Packages]] — lista pakietów (`all_packages`).
- [[Pkg-Prepare-Workspace]] / [[Pkg-Verify-And-Run-Script]] — wspólne funkcje.
- [[Pkg-Update-Ubuntu]] — odpowiednik do aktualizacji już zainstalowanego systemu.
- [[Pkg-Initial-Redhat]] / [[Pkg-Initial-Vanilla]] — warianty dla innych systemów.
