# `bash/functions.d/095_function_misc.sh`

Cztery eksportowane funkcje narzędziowe + `install_lib` — najważniejsza
funkcja w tym pliku, choć (nietypowo) **nie jest eksportowana**.

## `install_lib`

```bash
install_lib -r <repo_url> [-t <katalog>] [-e <plik>] [-x] [-p] [-h]
```

Klonuje repozytorium narzędzia do `$WORKSPACE_TOOLS/<nazwa>` (nazwa =
`-t` albo bazowa nazwa repo bez `.git`). **Fast-path**: jeśli katalog
docelowy już istnieje, funkcja **nie** klonuje ponownie — od razu
ewentualnie źródłuje `-e` (jeśli `-x`) i wraca, bez parsowania reszty
opcji przez `getopts`. Konsument: [[Bash-Customs]] (`shunit2`, `BashMan`,
`FossFLOW`, `maven-bash-completion`, `fix-comp`).

Flagi:

- `-e PLIK` — wskazuje plik wykonywalny w repo (nie sourcuje go sam).
- `-x` — dopiero ta flaga włącza faktyczny `source` pliku z `-e`.
- `-p` — **bezpieczne klonowanie repo prywatnego**: najpierw `GIT_TERMINAL_PROMPT=0
  git ls-remote` sprawdza dostęp **bez** interaktywnego promptu o hasło/token
  (inaczej brak dostępu zawiesiłby start powłoki na maszynie bez skonfigurowanego
  dostępu) — brak dostępu to ostrzeżenie i pominięcie, **nie błąd przerywający**
  resztę `bash_customs.sh`.

**Dlaczego `install_lib` nie jest eksportowana** (jedyna wyraźna
niekonsekwencja w tym pliku — pozostałe cztery funkcje są): używana
głównie z `bash_customs.sh`, sourcowanego w tej samej powłoce, więc
`export -f` nie jest jej tam potrzebne; nie ma w kodzie jawnego komentarza
tłumaczącego pominięcie, to obserwacja, nie udokumentowana decyzja.

## Pozostałe funkcje

### `weather CITY`

Pogoda z `wttr.in/<city>?format=%C+%t+%h+%w`, sformatowana w ramkę ASCII.

### `start_x`

`systemctl start lightdm` przez `make_me_sudo`. Wersja Linux; macOS
odmawia w `contexts/darwin.sh` (patrz [[Konteksty|Contexts]]).

### `generate_month_dirs`

Tworzy 12 katalogów `01-styczen` … `12-grudzien` w bieżącym katalogu,
pomijając już istniejące (`log_warn`, nie błąd).

### `tmux_dump [PLIK]`

Zrzuca pełny stan bieżącej sesji tmux (sesje, okna, panele, opcje
globalne) do pliku tekstowego — wymaga działania **wewnątrz** sesji tmux
(`$TMUX` musi być ustawione). Domyślna nazwa pliku:
`tmux-session-dump-<timestamp>.txt`.

## Zobacz też

- [[Bash-Customs]] — główny konsument `install_lib`.
- [[Konteksty|Contexts]] — `start_x` cieniowane na macOS.
