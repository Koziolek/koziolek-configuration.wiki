# `tmux/main.sh`

Podsystem tmux — najprostszy z czterech podsystemów ładowanych przez
`main.sh` ([[Architektura|Architecture]]). Jedno zadanie: podpina symlink
`~/.tmux.conf` → `tmux/tmux.conf` z repo.

```bash
export TMUX_CONFIGURATION_DIR="$MAIN_CONFIGURATION_DIR/tmux"

if [ ! -L "$HOME/.tmux.conf" ] || [ "$TMUX_CONFIGURATION_DIR/tmux.conf" -nt "$HOME/.tmux.conf" ]; then
    ln -sf "$TMUX_CONFIGURATION_DIR/tmux.conf" "$HOME/.tmux.conf"
fi
```

Symlink (nie kopia) — zmiany w `tmux/tmux.conf` w repo są widoczne od
razu, bez potrzeby ponownego uruchamiania czegokolwiek. Warunek `-nt`
(newer than) dotyczy głównie przypadku, gdy `~/.tmux.conf` **nie jest**
jeszcze symlinkiem (np. świeża instalacja albo stary plik użytkownika) —
wtedy `-L` jest fałszywe i symlink zostaje utworzony/nadpisany.

## Zobacz też

- [[Tmux-Conf]] — plik, na który wskazuje symlink.
- [[Tmux-Session-Init]] — layout startowy, uruchamiany przez `run_tmux`
  ([[Fd-000-Startup]]), niezależnie od tego pliku.
