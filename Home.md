# koziolek-configuration

Osobista konfiguracja środowiska powłoki — aliasy bash, funkcje, skróty git,
hooki, konfiguracje usług. Ładowana z `~/.bashrc` przez `main.sh` tego repo.

## Strony

- [[Architecture]] — ogólna architektura: punkt wejścia, podsystemy
  bash/git/services/tmux, `get_and_build`, bootstrap pakietów, testy.
- [[Contexts]] — system wykrywania kontekstu systemu (Ubuntu/Debian/macOS/
  Vanilla OS/WSL/RedHat) i warstwy nadpisań per-system.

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
