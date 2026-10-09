# `packages/link_claude_skills.sh`

Wspólna, sourcowana funkcja `link_claude_skills` — linkuje skille Claude Code
z prywatnego repo `klaudyna` do `~/.claude/skills`, dzięki czemu skille są
współdzielone między maszynami. Wołana w czterech `initial_packages_*.sh`
zaraz po `install_claude` (patrz [[Pkg-Initial-Ubuntu]]).

```bash
link_claude_skills
```

Każdy katalog `<klaudyna>/skills/<nazwa>/` staje się symlinkiem
`~/.claude/skills/<nazwa>` → `skills/<nazwa>/`.

## Zachowanie

- **Repo `klaudyna`**: `$KLAUDYNA_DIR` (domyślnie `~/workspace/tools/klaudyna`
  — to samo miejsce, do którego klonuje `install_lib` w [[Bash-Customs]]).
  Gdy brak, funkcja klonuje je **bez promptu o hasło/klucz** (`BatchMode`,
  `GIT_TERMINAL_PROMPT=0`; adres `$KLAUDYNA_URL`).
- **Brak dostępu** (repo prywatne, świeża maszyna bez klucza SSH) =
  ostrzeżenie i `return 0` — nie przerywa skryptu pod `set -e`.
- **Idempotentna**: istniejący symlink jest odświeżany; istniejący prawdziwy
  katalog/plik w `~/.claude/skills` (np. `synced`) zostaje nietknięty z
  ostrzeżeniem.
- Zmienne: `KLAUDYNA_DIR`, `KLAUDYNA_URL`, `CLAUDE_SKILLS_DIR`.

## Lokalnie-albo-z-GitHuba

Ten sam wzorzec co `prepare_workspace` ([[Pkg-Prepare-Workspace]]): plik
sourcowany z `$SCRIPT_DIR`, a gdy skrypt idzie przez `curl … | bash` —
pobierany z `raw.githubusercontent.com`.

## Testy

`test/unit/test_link_claude_skills.sh` (mock `git`): linkowanie wszystkich
skilli, idempotencja, zachowanie prawdziwego katalogu, klonowanie gdy brak,
brak dostępu.

## Zobacz też

- [[Pkg-Initial-Ubuntu]] / [[Pkg-Initial-Mac]] / [[Pkg-Initial-Redhat]] /
  [[Pkg-Initial-Vanilla]] — konsumenci.
- [[Bash-Customs]] — `install_lib -p` dla `klaudyna`.
