# `tmux/tmux.conf`

Konfiguracja tmux, symlinkowana pod `~/.tmux.conf` przez [[Tmux-Main]].
Krótka — kilka ustawień, nie rozbudowany theme/statusline.

## Zawartość

```tmux
if-shell '[ "$(uname)" = "Darwin" ] && [ -x /opt/homebrew/bin/bash ]' \
    'set-option -g default-shell /opt/homebrew/bin/bash'

bind c new-window -c "#{pane_current_path}"
bind '"' split-window -c "#{pane_current_path}"
bind % split-window -h -c "#{pane_current_path}"

set-option -g update-environment "CLAUDE_CODE_SSE_PORT ENABLE_IDE_INTEGRATION TERMINAL_EMULATOR"

set -g base-index 1
setw -g pane-base-index 1
set -g renumber-windows on
```

- **macOS**: jeśli Homebrew ma bash (`/opt/homebrew/bin/bash` — nowszy niż
  systemowy `/bin/bash` z macOS, wciąż w wersji 3.2), tmux używa go jako
  domyślnej powłoki.
- **`bind c`/`"`/`%`** — nowe okno/panel dziedziczy bieżącą ścieżkę
  (`#{pane_current_path}`) zamiast zawsze zaczynać w `$HOME` — domyślne
  zachowanie tmux bez tego ustawienia.
- **`update-environment`** — dopisuje zmienne integracji Claude Code do
  listy, którą tmux odświeża w istniejących panelach przy `attach` (obok
  wbudowanej domyślnej listy, np. `DISPLAY`/`SSH_AUTH_SOCK`) — bez tego
  nowa sesja Claude Code w IDE nie "widziałaby" tych zmiennych w panelach
  tmuksa dołączonych po fakcie.
- **`base-index 1`/`pane-base-index 1`** — okna/panele numerowane od `1`,
  nie od `0` (`0` jest niewygodne do wpisania na klawiaturze obok `1`-`9`).
- **`renumber-windows on`** — po zamknięciu okna reszta się przenumerowuje,
  bez dziur w numeracji.

## Zobacz też

- [[Tmux-Main]] — mechanizm symlinku.
- [[Tmux-Session-Init]] — layout startowy sesji `main`.
