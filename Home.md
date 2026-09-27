# koziolek-configuration

Osobista konfiguracja środowiska powłoki — aliasy bash, funkcje, skróty git,
hooki, konfiguracje usług. Ładowana z `~/.bashrc` przez `main.sh` tego repo.

## Strony

- [[Architecture]] — ogólna architektura: punkt wejścia, podsystemy
  bash/git/services/tmux, `get_and_build`, bootstrap pakietów, testy.
- [[Contexts]] — system wykrywania kontekstu systemu (Ubuntu/Debian/macOS/
  Vanilla OS/WSL/RedHat) i warstwy nadpisań per-system.

## Dokumentacja techniczna — `bash/` (core)

- [[Bash-Functions]] — `bash_functions.sh`: `source_directory`/`source_if_exists`,
  `parse_git_branch`, `check_workspace`, `update_asdf`, `reload_config`.
- [[Bash-Exports]] — zmienne środowiskowe, `PATH`, `DOCKER_CLI`/`DOCKER_COMPOSE`, SDKMAN.
- [[Bash-Aliases]] — aliasy wspólne (per-system w [[Contexts]]).
- [[Bash-Colors]] — zmienne `$C_*`, `supports_colors`.
- [[Bash-Completion]] — dopełnianie bash/git/asdf/Maven/`mvnd`, lazy-loading.
- [[Bash-History]] — konfiguracja historii powłoki.
- [[Bash-Misc]] — `checkwinsize`, lazy-load `thefuck`.
- [[Bash-Chat]] — `dżepetto`, klient CLI ChatGPT.
- [[Bash-Start-Window]] — `run_tmux`/`resize_to_full`/`print_logo` przy starcie okna.
- [[Bash-Customs]] — `install_lib` per-maszyna (shunit2, BashMan, fix-comp...).

## Dokumentacja techniczna — `services/`

- [[Services-Functions]] — `services_functions.sh`: orkiestracja
  konfiguracji usług (nginx/postgres/nexus, certyfikaty JVM).
- [[Nginx-Ssl-Setup]] — `prepare_cert`, self-signed TLS dla domowego serwera.
- [[Nexus-Key-Setup]] — `prepare_key`, sekret Nexusa.

## Dokumentacja techniczna — `git/`

- [[Git-Functions]] — `git_functions.sh`: mechanizm `git fun`, tworzenie
  gałęzi, `git_vomit`/`git_bleeh`, `git_armageddon`.
- [[Hub-Functions]] — `hub_functions.sh`: integracja z GitHubem przez `hub`.
- [[Git-Aliases]] — pełna tabela `git <alias>` → polecenie.
- [[Git-Hook-Multihooks-Template]] — dispatcher wielu skryptów na jeden hook.
- [[Git-Hook-Conventional-Commit]] — walidacja formatu wiadomości commita.
- [[Git-Hook-No-Main-Commit]] / [[Git-Hook-No-Dev-Commit]] — blokada commitów na wybraną gałąź.
- [[Git-Hook-Add-Branch-To-Commit-Msg]] — dopisanie nazwy gałęzi do wiadomości commita.
- [[Git-Config-Template]] — model stub + generated dla `~/.gitconfig`.
- [[Git-Migrate-Gitconfig]] — migracja ze starego modelu.
