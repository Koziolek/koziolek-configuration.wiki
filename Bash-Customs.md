# `bash/bash_customs.sh`

Ostatni plik ładowany przez `bash/main.sh`, **po** `load_contexts` — miejsce
na nadpisania **per-maszyna** (nie per-system, jak `bash/contexts/`, patrz
[[Konteksty]]). W repo zawiera domyślną zawartość autora; na innej
maszynie ten plik można swobodnie dostosować lokalnie.

## Zawartość

```bash
install_lib -r "https://github.com/kward/shunit2.git" -t "shunit2" -e "shunit2.sh"
install_lib -r "https://github.com/Koziolek/BashMan.git" -t "BashMan" -e "bashman.sh" -x
install_lib -r "https://github.com/Koziolek/FossFLOW.git" -t "FossFLOW"
install_lib -r "https://github.com/juven/maven-bash-completion.git" -t "maven-bash-completion"
install_lib -r "git@github.com:Koziolek/klaudyna.git" -t "klaudyna" -p
install_lib -r "git@github.com:Koziolek/fix-comp.git" -t "fix-comp" -p
install_lib -r "https://github.com/cldotdev/claude-bash-completion.git" -t "claude-bash-completion"
```

Siedem wywołań `install_lib` (`bash/functions.d/095_function_misc.sh`) —
klonuje każde repo do `$WORKSPACE_TOOLS/<nazwa>`, jeśli jeszcze nie
istnieje (fast-path bez klonowania przy kolejnych uruchomieniach). Flaga
`-e PLIK` wskazuje plik wykonywalny w sklonowanym repo, ale sam **nie**
źródłuje go — dopiero `-x` włącza faktyczny `source` tego pliku, i w tym
pliku dotyczy to **tylko `BashMan`** (`bashman.sh`). `shunit2` dostaje
`-e` bez `-x` — repo zostaje sklonowane, ale `shunit2.sh` **nie** jest
sourcowany przy starcie powłoki (test runner go woła bezpośrednio, gdy
trzeba — patrz [[Test-Guide]]). `FossFLOW`/`maven-bash-completion`/
`klaudyna`/`fix-comp`/`claude-bash-completion` mają tylko klon, bez `-e`/sourcowania. `-p` (dla `klaudyna` i `fix-comp`) — repo
**prywatne**: najpierw sprawdza dostęp bez promptu o hasło/token; brak
dostępu to ostrzeżenie i pominięcie, nie błąd przerywający resztę pliku.

`klaudyna` to prywatny warsztat skilli Claude Code (`/prepare-commit`,
`/create-skill`); skille są podlinkowywane do `~/.claude/skills` przy instalacji
przez [[Pkg-Link-Claude-Skills]]. `claude-bash-completion` dostarcza dopełnianie
polecenia `claude` (sourcowane w [[Bash-Completion]]).

`fix-comp` to repo z narzędziami diagnostycznymi (`run_diagnostic`,
`hwinfo` w `functions.d/140_function_diagnostic.sh` go wołają), reszta to
narzędzia pomocnicze (`shunit2` — framework testowy tego repo, `BashMan`,
`FossFLOW`, dopełnianie Mavena).

Na końcu — symlink `~/.maven-bash-completion` → `$WORKSPACE_TOOLS/maven-bash-completion`,
tworzony tylko jeśli jeszcze nie istnieje (ani jako symlink, ani jako
katalog) — konsumowany przez [[Bash-Completion]].

## Zobacz też

- [[Konteksty]] — nadpisania per-system, ładowane **przed** tym plikiem.
- [[Bash-Completion]] — konsument symlinku `~/.maven-bash-completion`.
