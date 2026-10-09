# `bash/bash_completion.sh`

Dopełnianie (tab-completion) dla `bash`, `git` (przez alias `g`), `asdf`,
Mavena i `mvnd` — z **lazy-loadingiem** tam, gdzie ładowanie kompletnego
systemu dopełniania miałoby zauważalny koszt przy starcie każdej sesji
terminala.

## `complete -D` — globalny lazy-loader

```bash
complete -D -F _lazy_completion
```

`complete -D` rejestruje **domyślną** funkcję dopełniania dla **każdego**
polecenia bez własnej, jawnie zarejestrowanej reguły. `_lazy_completion`
sama się odinstalowuje (`unset -f`) przy pierwszym naciśnięciu Tab, dopiero
wtedy szuka i sourcuje prawdziwy `bash_completion` (próbuje kilku ścieżek —
Linux, Homebrew Apple Silicon/Intel). Efekt: cały ciężki mechanizm
dopełniania bashowego ładuje się dopiero przy pierwszym realnym użyciu,
nie przy starcie powłoki.

## `_git_lazy` — dopełnianie `g` (alias na `git`)

Analogiczny lazy-load, tylko dla samego dopełniania gita pod aliasem `g`
(patrz [[Bash-Aliases]]) — bo `g` nie jest literalnie `git`, więc domyślne
dopełnianie gita by go nie objęło. Po pierwszym Tab sourcuje skrypt
dopełniania gita (kilka możliwych ścieżek) i rejestruje
`__git_wrap__git_main` bezpośrednio pod `g`.

## `asdf`, Maven, `mvnd`

- **asdf**: dopełnianie generowane raz (`asdf completion bash`) i
  cachowane w `~/.cache/asdf_bash_completion`, regenerowane tylko gdy
  binarka `asdf` jest nowsza niż cache (`-nt`) — uniknięcie wywoływania
  `asdf completion` (subprocess) przy każdym starcie powłoki.
- **Maven**: jeśli `mvn` nie jest zainstalowane — instaluje przez `sdk i
  maven` **przy starcie powłoki** (jedyny taki przypadek w tym pliku —
  reszta tylko dopełnia istniejące narzędzia). Dopełnianie z
  `~/.maven-bash-completion/bash_completion.bash` (symlink instalowany
  przez [[Bash-Customs]]).
- **`mvnd`**: analogicznie instaluje `sdk i mvnd` przy braku, dopełnianie z
  `$MVND_HOME/bin/mvnd-bash-completion.bash`.

## `claude`

Jeśli istnieje `$WORKSPACE_TOOLS/claude-bash-completion/claude-completion.bash`
(repo klonowane przez [[Bash-Customs]]), plik jest sourcowany — dopełnianie
podkomend i opcji CLI `claude`. Test: `test/unit/test_claude_completion.sh`.

## Zobacz też

- [[Bash-Aliases]] — alias `g` na `git`/`hub`, konsument `_git_lazy`.
- [[Bash-Customs]] — instalacja `maven-bash-completion` (`install_lib` +
  symlink `~/.maven-bash-completion`).
