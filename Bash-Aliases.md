# `bash/bash_aliases.sh`

Aliasy **wspólne** dla wszystkich systemów. Aliasy swoiste dla konkretnego
systemu (`in-window`, `alert`, `ls --color`/`-G`, `time`, `cozy`, `iotop`,
`fd`, `fix-net`) mieszkają w `bash/contexts/{linux,debian,vanilla,darwin,wsl}.sh`
(patrz [[Konteksty|Contexts]]) — ładowane **po** tym pliku, więc nadpisują
wspólne definicje, gdzie trzeba.

## Zawartość

| Alias | Polecenie | Uwaga |
|---|---|---|
| `g` | `git` | nadpisywane na `hub`, jeśli zainstalowany (`command -v hub`) |
| `gst` | `git status` | |
| `workspace` | `cd $HOME/workspace` | |
| `ll` / `la` / `l` | `ls -al` / `ls -alt` / `ls -CF` | |
| `..` / `cd..` | `cd ..` | literówka `cd..` też obsłużona |
| `pack-repo` | pakowanie repo do `p.zip` → base64 → `p` + `md5sum` | |
| `unpack-repo` | odwrotność `pack-repo`, czyści pliki `*_remot` (`fd`) | |
| `order66` / `omega-protocol` | `exterminatus` | żartobliwe aliasy do `git_exterminatus` (patrz [[Git-Functions]]) |
| `claude-local` | `claude` przez lokalny Ollama (`qwen3-coder`) zamiast Anthropic API | |
| `rc` | `reload_config` | patrz [[Bash-Functions]] |

## Zobacz też

- [[Konteksty|Contexts]] — aliasy per-system, ładowane po tym pliku.
- [[Bash-Functions]] — `reload_config` (`rc`).
- [[Git-Functions]] — `git_exterminatus` (`order66`/`omega-protocol`).
