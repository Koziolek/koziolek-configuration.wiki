# `bash/bash_exports.sh`

Zmienne środowiskowe i `PATH` wspólne dla całej konfiguracji. Ładowany po
`functions.d/` (przez `bash_functions.sh`), więc może bezpiecznie wołać
`parse_git_branch` w PS1.

## Kluczowe bloki

- **`PS1`** — prompt z `parse_git_branch` (patrz [[Bash-Functions]]),
  `PROMPT_DIRTRIM=3`.
- **`WORKSPACE`/`WORKSPACE_TOOLS`** — `$HOME/workspace` i
  `$HOME/workspace/tools`, bazowe katalogi dla `install_lib`
  (`bash/functions.d/095_function_misc.sh`) i `bash_customs.sh` (patrz
  [[Bash-Customs]]).
- **`DOCKER_CLI`/`DOCKER_COMPOSE`** — **neutralny probe**, nie twarde
  ustawienie: `docker` → `podman` → fallback `docker` (dla `DOCKER_CLI`);
  `docker compose` → `podman-compose` → `docker-compose` → pusty (dla
  `DOCKER_COMPOSE`). Bez `log_error` przy braku — kontekst `vanilla.sh`
  (patrz [[Konteksty]]) nadpisuje to na `podman`/`podman-compose`
  jawnie. Funkcje w `functions.d/` używają `${DOCKER_CLI:-docker}`, nie
  gołego `docker`, żeby ten probe miał sens.
- **`GPG_TTY`** — `$(tty)`, tylko gdy `[ -t 0 ]` (terminal interaktywny,
  inaczej `tty` zwróciłoby błąd w skryptach/CI). Potrzebne przez
  `gpg-agent` do wyświetlenia promptu PIN — patrz [[Fd-155-Git-Signing]].
- **`PRINTER`** — nazwa domyślnej drukarki (`L6170`) dla poleceń `lp`/`lpr`
  wołanych bez `-d`.
- **`CLAUDE_SKILL_CONFIG`** — `$WORKSPACE/ai/claude/config.json`, ścieżka do
  pliku konfiguracyjnego czytanego przez skille Claude Code specyficzne dla
  tej maszyny (osobne, prywatne repo `ai/claude` w `$WORKSPACE`, poza tym
  repozytorium).
- **`PATH`** — dokłada, w kolejności: shimy asdf
  (`${ASDF_DATA_DIR:-$HOME/.asdf}/shims`) i `$HOME/.local/bin`, oba na
  początek `PATH` (priorytet nad systemowymi wersjami tych samych narzędzi).
- **Sekrety (`~/.senv`)** — tworzony automatycznie (tryb `400`) przy
  pierwszym uruchomieniu, jeśli nie istnieje; potem sourcowany. Tu, nie w
  repo, lądują klucze API i hasła — `.senv.template` w repo dokumentuje
  oczekiwane zmienne.
- **SDKMAN** — eksportuje `SDKMAN_DIR`, dokłada `bin/` **aktualnie
  aktywnych** (`current`) kandydatów sdkman do `PATH` oraz `JAVA_HOME`/
  `MAVEN_HOME`/`MVND_HOME`/`QUARKUS_HOME`, jeśli istnieją. Samo
  `sdkman-init.sh` **nie** jest sourcowane tutaj wprost — `_sdkman_init`
  jest dopisywane do `PROMPT_COMMAND` i uruchamia się (usuwając samo siebie
  z `PROMPT_COMMAND`) dopiero **przed pierwszym promptem**, nie przy
  starcie powłoki. To celowy lazy-load: `sdkman-init.sh` jest wolny, a
  większość sesji terminala nie potrzebuje go natychmiast.

## Zobacz też

- [[Architektura]] — pełna kolejność ładowania `bash/main.sh`.
- [[Konteksty]] — jak `vanilla.sh`/`darwin.sh` nadpisują
  `DOCKER_CLI`/`DOCKER_COMPOSE` ustawione tutaj.
