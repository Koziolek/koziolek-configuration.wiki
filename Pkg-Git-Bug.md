# `packages/commons/git_bug.sh`

Wspólne `install_git_bug` / `update_git_bug` dla `{ubuntu,vanilla,redhat}`
(`install.sh` po `install_calibre`, `update.sh` po `update_calibre`).
Sourcowane przez `$COMMONS_DIR`. Na macOS `git-bug` idzie przez brew
(`mac/brew_packages.sh`, [[Pkg-Brew-Packages]]) — instaluje go zwykła pętla
pakietów.

## Mechanizm — bez sudo

Brak repo apt/yum, więc tarball z GitHub Releases, **bez roota**: binarka w
`${GIT_BUG_INSTALL_DIR:-~/.local/bin}` (jak `claude`/`asdf`), dzięki czemu
aktualizacja działa też z crona użytkownika.

1. Najnowsza wersja z przekierowania `…/releases/latest` (bez API i limitu
   zapytań).
2. Zainstalowana wersja z drugiego pola `git-bug version`. Równe → brak
   pobierania; brak/starsza → pobranie.
3. Weryfikacja sha256 z `checksums.txt`, atomowa podmiana binarki.
4. Z tarballa idą też strony man (`man/*.1` → `$GIT_BUG_DATA_DIR/man/man1`) i
   bash completion (`completion/bash/git-bug` →
   `$GIT_BUG_DATA_DIR/bash-completion/completions/git-bug`), też bez sudo;
   `GIT_BUG_DATA_DIR` domyślnie `${XDG_DATA_HOME:-~/.local/share}`.

„Aktualny” = wersja równa **i** man + completion na miejscu — inaczej tarball
jest pobierany ponownie, a dokumenty uzupełniane. Brak `man/`/`completion/` w
wydaniu = ostrzeżenie, binarka i tak się instaluje.

Jedna ścieżka dla instalacji i aktualizacji (`update_git_bug` instaluje, gdy
brak). Nieinteraktywne, zawsze `return 0` (błąd = ostrzeżenie). Architektury
amd64/arm64.

Alias `gb='git bug'` (`bash/bash_aliases.sh`) powstaje tylko gdy `git-bug` jest
w `PATH` i `gb` nie jest już innym poleceniem.

## Testy

`test/unit/test_git_bug.sh`; weryfikacja markerami w logu e2e (binarka, `man -w
git-bug`, completion ładowane leniwie, no-op przy drugim wywołaniu) — patrz
[[Test-Guide]].

## Zobacz też

- [[Pkg-Initial-Ubuntu]] / [[Pkg-Initial-Vanilla]] / [[Pkg-Initial-Redhat]] —
  `install_git_bug`.
- [[Pkg-Update-Ubuntu]] / [[Pkg-Update-Vanilla]] / [[Pkg-Update-Redhat]] —
  `update_git_bug`.
