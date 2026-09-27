# `bash/bash_colors.sh`

Zmienne kolorów ANSI (`$C_RED`, `$C_GREEN`, ... `$C_NC`) używane w całym
repo do wyjścia terminala — **zamiast** surowych sekwencji escape wpisanych
wprost w kodzie (konwencja opisana w `CLAUDE.md`). Konsument główny:
`log_message`/`log_info`/`log_error`/... (`bash/functions.d/010_function_log.sh`).

## Warunkowe ustawianie

```bash
if supports_colors; then
  export C_RED=$'\033[0;31m'
  ...
else
  export C_RED=''
  ...
fi
```

`supports_colors` (`bash/functions.d/000_functions_startup.sh`,
eksportowana) decyduje, czy terminal w ogóle obsługuje kolory — jeśli nie,
**wszystkie** zmienne kolorów są pustymi stringami, więc kod używający
`${C_RED}...${C_NC}` działa identycznie (bez efektu wizualnego) zamiast
wypisywać surowe kody escape na terminalu, który ich nie rozumie.

Testy shunit2 w tym repo **jawnie eksportują** te zmienne jako puste
stringi na początku (`export C_RED='' C_GREEN='' ...`) — nie sourcują tego
pliku — żeby testy nie zależały od wykrywania terminala.

## Paleta

`C_RED`, `C_GREEN`, `C_YELLOW`, `C_ORANGE`, `C_BLUE`, `C_LBLUE`,
`C_PURPLE`, `C_CYAN`, `C_WHITE`, `C_BOLD`, `C_NC` (reset).

## Zobacz też

- strona modułu `010_function_log.sh` pod [[Home]] — główny konsument tych
  zmiennych (`log_info`/`log_warn`/`log_error`/...).
