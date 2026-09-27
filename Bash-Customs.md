# `bash/bash_customs.sh`

Ostatni plik ładowany przez `bash/main.sh`, **po** `load_contexts` — miejsce
na nadpisania **per-maszyna** (nie per-system, jak `bash/contexts/`, patrz
[[Konteksty|Contexts]]). W repo zawiera domyślną zawartość autora; na innej
maszynie ten plik można swobodnie dostosować lokalnie.

## Zawartość

```bash
install_lib -r "https://github.com/kward/shunit2.git" -t "shunit2" -e "shunit2.sh"
install_lib -r "https://github.com/Koziolek/BashMan.git" -t "BashMan" -e "bashman.sh" -x
install_lib -r "https://github.com/Koziolek/FossFLOW.git" -t "FossFLOW"
install_lib -r "https://github.com/juven/maven-bash-completion.git" -t "maven-bash-completion"
install_lib -r "git@github.com:Koziolek/fix-comp.git" -t "fix-comp" -p
```

Pięć wywołań `install_lib` (`bash/functions.d/095_function_misc.sh`) —
klonuje każde repo do `$WORKSPACE_TOOLS/<nazwa>`, jeśli jeszcze nie
istnieje (fast-path bez klonowania przy kolejnych uruchomieniach). Flaga
`-e PLIK` wskazuje plik wykonywalny w sklonowanym repo, ale sam **nie**
źródłuje go — dopiero `-x` włącza faktyczny `source` tego pliku (dla
`shunit2`/`BashMan` w tym pliku; `FossFLOW`/`maven-bash-completion`/
`fix-comp` mają tylko klon, bez sourcowania). `-p` (dla `fix-comp`) — repo
**prywatne**: najpierw sprawdza dostęp bez promptu o hasło/token; brak
dostępu to ostrzeżenie i pominięcie, nie błąd przerywający resztę pliku.

`fix-comp` to repo z narzędziami diagnostycznymi (`run_diagnostic`,
`hwinfo` w `functions.d/140_function_diagnostic.sh` go wołają), reszta to
narzędzia pomocnicze (`shunit2` — framework testowy tego repo, `BashMan`,
`FossFLOW`, dopełnianie Mavena).

Na końcu — symlink `~/.maven-bash-completion` → `$WORKSPACE_TOOLS/maven-bash-completion`,
tworzony tylko jeśli jeszcze nie istnieje (ani jako symlink, ani jako
katalog) — konsumowany przez [[Bash-Completion]].

## Zobacz też

- [[Konteksty|Contexts]] — nadpisania per-system, ładowane **przed** tym plikiem.
- [[Bash-Completion]] — konsument symlinku `~/.maven-bash-completion`.
