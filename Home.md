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
