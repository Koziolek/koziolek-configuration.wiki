# `bash/bash_start_window.sh`

Ostatni z nazwanych plików sourcowanych przez `bash/main.sh` przed
`load_contexts`/`bash_customs` — trzy wywołania funkcji uruchamiane przy
**każdym** starcie nowego okna/sesji terminala:

```bash
run_tmux
resize_to_full
print_logo
```

Wszystkie trzy zdefiniowane w
`bash/functions.d/000_functions_startup.sh`:

- **`run_tmux`** — dołącza/tworzy sesję tmux (patrz [[Home]], moduł
  `000_functions_startup.sh`, oraz `tmux/` w [[Home]]).
- **`resize_to_full`** — próbuje przełączyć terminal na pełny ekran,
  rozpoznając środowisko graficzne przez `detect_display_env`
  (`functions.d/130_function_screen.sh`).
- **`print_logo`** — ASCII-art logo (`bash/logo-ascii-art.txt`) +
  asynchroniczne `neofetch` w tle.

Kolejność ma znaczenie, ale nie tak, jak można by pomyśleć na pierwszy
rzut oka: `run_tmux` kończy się przez `exec tmux attach-session` —
**podmienia bieżący proces powłoki** na tmux, więc `resize_to_full`/
`print_logo` w tym konkretnym wywołaniu `bash_start_window.sh` **nigdy się
nie wykonują** (proces, który miałby je uruchomić, już nie istnieje). Mimo
to obie funkcje faktycznie odpalają się widocznie dla użytkownika — bo
każde nowe okno/panel wewnątrz tej sesji tmux od nowa sourcuje cały
`~/.bashrc`, a wtedy `run_tmux` widzi ustawione `$TMUX` i po prostu wraca
(`return 0`), pozwalając kolejnym dwóm liniom wykonać się normalnie w tej
nowej powłoce.

## Zobacz też

- [[Architektura|Architecture]] — pełna kolejność ładowania `bash/main.sh`,
  gdzie ten plik jest ostatnim krokiem przed `load_contexts`.
