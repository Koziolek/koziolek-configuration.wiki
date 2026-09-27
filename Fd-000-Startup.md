# `bash/functions.d/000_functions_startup.sh`

Pierwszy plik alfabetyczny w `functions.d/`, ładowany przez `source_directory`
z [[Bash-Functions]]. **Jedyny** plik w `functions.d/`, którego funkcje
**nie są eksportowane** — na końcu pliku wprost: *"DO NOT EXPORT FUNCTIONS —
We need them only during evaluation of $HOME/.bashrc file, and they should
not be available after that."* Wszystkie poniższe funkcje żyją więc tylko
w powłoce, która je zdefiniowała (nie w podprocesach).

## Funkcje

### `resize_to_full`

Przełącza aktywne okno terminala na pełny ekran przy starcie, jeśli
jeszcze nim nie jest. Routing po `detect_display_env`
(`functions.d/130_function_screen.sh`) — **nie** po heurystyce `$DISPLAY`,
bo pod Wayland Xwayland i tak ustawia `$DISPLAY=:0`, co fałszywie
kierowałoby na gałąź X11.

- `gnome`/`""`/`wayland`/`wlroots`/`darwin` → w większości no-op lub
  `gdbus`/`swaymsg` (gdy dostępne).
- `x11` → `xdotool` F11, ale **tylko jeśli** bieżący rozmiar okna nie jest
  już maksymalny — sprawdzane przez cache `~/.cache/display_max_size_<display>`
  z `xrandr`, wygasający po godzinie (żeby podpięcie innego monitora o
  innej natywnej rozdzielczości nie zostało na stałe z nieaktualnym wpisem).

### `run_tmux`

Dołącza do sesji tmux `"main"` (tworzy ją i odpala `tmux/session-init.sh`,
jeśli jeszcze nie istnieje), **tylko** gdy `tmux` jest zainstalowany i nie
jesteśmy już wewnątrz tmux/screen. Kończy się przez `exec tmux
attach-session` — **podmienia proces powłoki** na tmux, więc kod
`bash_start_window.sh` po `run_tmux` w tym konkretnym wywołaniu nigdy się
nie wykonuje; wykonuje się dopiero w nowej powłoce każdego okna/panelu
wewnątrz tmuksa (tam `$TMUX` jest już ustawione, więc `run_tmux`
natychmiast wraca).

### `print_logo`

ASCII-art logo (`bash/logo-ascii-art.txt`) przez `neofetch --ascii`,
uruchamiane **asynchronicznie w tle** (`&`), z wynikiem doklejonym do
`PROMPT_COMMAND` jako `_show_logo` — wypisuje się dopiero przed pierwszym
promptem, nie blokuje startu powłoki czekaniem na `neofetch`. Funkcja
`_show_logo` sama się usuwa z `PROMPT_COMMAND` i `unset -f` po jednorazowym
użyciu.

### `supports_colors`

`true`, gdy stdout jest terminalem (`-t 1`) **i** `tput colors` zwraca
≥8. Konsument: [[Bash-Colors]] (warunkowe ustawianie `$C_*`).

### `set_dirtrim_by_path_length`

Ustawia `PROMPT_DIRTRIM` na `1` (agresywne skracanie ścieżki w prompcie),
jeśli ścieżka bieżącego katalogu (po podmianie `$HOME` na `~`) jest
dłuższa niż 20 znaków, inaczej `3`. Zadeklarowana, ale **nie** jest
domyślnie podpięta pod `PROMPT_COMMAND` — pierwsza linia `bash_exports.sh`
(patrz [[Bash-Exports]]) ma to wywołanie zakomentowane.

### `verify_configuration`

Cienki wrapper: woła `check_workspace` (patrz [[Bash-Functions]]) i zawsze
zwraca `0`.

## Zobacz też

- [[Bash-Functions]] — `source_directory`, mechanizm ładowania `functions.d/`.
- [[Bash-Start-Window]] — kolejność `run_tmux`/`resize_to_full`/`print_logo`
  przy starcie okna, ten sam mechanizm `exec` opisany dokładniej.
- [[Fd-130-Screen]] — `detect_display_env`, na którym opiera się `resize_to_full`.
