# `tmux/session-init.sh`

Tworzy początkowy layout sesji tmux `"main"` — trzy okna, uruchamiane
**tylko raz**, gdy sesja jeszcze nie istnieje. Wywoływane z `run_tmux`
([[Fd-000-Startup]]).

## Okna

1. **SERVER** — trzy panele: górny-lewy w `~/workspace/java/ghost-track`
   (`ctop`), górny-prawy w `~/workspace/pansa/local-env-manager`
   (`python3 jacoco_servery.py`), dolny-lewy w `ghost-track` (`./start.sh`).
2. **STATE** — `htop`.
3. **HOME** — pusta powłoka w `$HOME`, aktywna po zakończeniu layoutu
   (`tmux select-window -t HOME`).

To osobista konfiguracja autora repo — katalogi projektów (`ghost-track`,
`local-env-manager`) są mu specyficzne, nie generyczne dla każdej maszyny.

## Zabezpieczenie: brak katalogu ≠ błąd

```bash
_dir_or_home() { [ -d "$1" ] && echo "$1" || echo "$HOME"; }
_run_if_dir()  { [ -d "$2" ] && tmux send-keys -t "$1" "$3" Enter; return 0; }
```

Na maszynie **bez** tych osobistych projektów panele po prostu zostają
pustą powłoką w `$HOME`, zamiast próbować `cd` do nieistniejącego
katalogu albo odpalić polecenie w złym miejscu (`ctop`/`jacoco_servery.py`
po prostu się nie uruchamiają, bez błędu blokującego resztę layoutu). Ten
sam layout (podział okien, nazwy) jest więc identyczny na każdej maszynie —
zmienia się tylko, czy panele faktycznie coś uruchamiają.

## Zobacz też

- [[Fd-000-Startup]] — `run_tmux`, jedyny konsument tego skryptu.
- [[Tmux-Main]] — symlink `~/.tmux.conf`, niezależny mechanizm.
