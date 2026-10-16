# `packages/mac/install.sh`

Instalacja początkowa dla macOS. Struktura analogiczna do
[[Pkg-Initial-Ubuntu]] (raport + instalacja pakietów + narzędzia
deweloperskie), ale menedżer pakietów to Homebrew, nie apt.

## Kolejność

```bash
install_homebrew         # jeśli brak brew — verify_and_run_script + eval shellenv
# ... minimal_tools (curl/wget) przez brew ...
install_brew_packages "${minimal_tools[@]}" / system_tools / shell_tools / image_tools / diag_tools
prepare_workspace
install_asdf
install_rust_and_difft
install_sdkman
install_gh
install_claude           # brew install --cask claude-code
install_calibre          # brew install --cask calibre
link_claude_skills       # skille z klaudyna -> ~/.claude/skills
install_docker           # ręczna zgoda: Docker Desktop przez brew cask albo link do pobrania
prepare_bashrc
```

**Homebrew instalowany jako pierwszy krok**, przed nawet `minimal_tools` —
bo `install_homebrew` sama woła `verify_and_run_script`
([[Pkg-Verify-And-Run-Script]]), która potrzebuje `$SCRIPT_DIR` policzonego
wcześniej niż w pozostałych trzech `*/install.sh` (tam liczony
dopiero przy okazji listy pakietów).

## Różnice względem Ubuntu

- **`install_docker` pyta o zgodę**, zamiast instalować automatycznie —
  Docker Desktop na macOS to duża aplikacja GUI (`brew install --cask
  docker`), nie demon systemowy jak na Linuksie; skrypt podaje też link do
  ręcznego pobrania jako alternatywę.
- **Brak `install_git_bug`** — `git-bug` jest w `brew_packages.sh`
  ([[Pkg-Brew-Packages]]), instaluje go pętla pakietów.
- **Brak `install_kubectl`/`install_apps`** (Spotify/1Password/Steam) —
  na macOS te aplikacje instaluje się przez `brew install --cask`
  bezpośrednio, poza scope tego skryptu.
- **`prepare_bashrc` dodatkowo tworzy `~/.bash_profile`**, jeśli nie
  istnieje — macOS (inaczej niż Linux) domyślnie czyta `.bash_profile`,
  nie `.bashrc`, dla powłok logowania; wygenerowany `.bash_profile`
  po prostu sourcuje `.bashrc`.

## Claude Code i skille

`install_claude` (po `install_gh`) instaluje Claude Code: `brew install --cask claude-code`. Idempotentna
(`command -v claude` / `brew list --cask claude-code`). Zaraz po niej `link_claude_skills` ([[Pkg-Link-Claude-Skills]])
linkuje skille z repo `klaudyna` do `~/.claude/skills`; brak dostępu do
prywatnego repo to ostrzeżenie i pominięcie, nie błąd.

## Zobacz też

- [[Pkg-Brew-Packages]] — lista pakietów.
- [[Pkg-Verify-And-Run-Script]] — weryfikacja instalatora Homebrew.
- [[Pkg-Update-Mac]] — odpowiednik do aktualizacji.
- [[Pkg-Initial-Ubuntu]] — wersja referencyjna dla Linuksa.
