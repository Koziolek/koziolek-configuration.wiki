# `services/services_functions.sh`

Główny plik podsystemu usług — kopiuje szablony konfiguracji z repo
(`$SERVICES_CONFIGURATION_DIR`) do katalogów danych usług
(`$SERVICES_DATA/<usługa>_data`), które potem montuje `docker-compose.yaml`
(`services/docker/docker-compose.yaml`). Sourcowany przez `services/main.sh`
jako część [[architektury|Architecture]] repo (podsystem `services/`, patrz
"Punkt wejścia").

Zmienne katalogów (eksportowane w `services/main.sh`):

| Zmienna | Wartość | Usługa |
|---|---|---|
| `SERVICES_DATA` | `$WORKSPACE_TOOLS/_data` | katalog nadrzędny |
| `NGINX_DATA` | `$SERVICES_DATA/nginx_data` | reverse proxy (`nginx-proxy`) |
| `POSTGRES_DATA` | `$SERVICES_DATA/postgres_data` | baza (`home-db`) |
| `NEXUS_DATA` | `$SERVICES_DATA/nexus_data` | repozytorium Maven/npm (`nexus`) |

`SERVICES_CONFIGURATION_DIR` (eksportowane w root `main.sh`) wskazuje na
`services/` w repo — to stąd kopiowane są szablony.

## Funkcje

### `configurate_nginx`

Kopiuje `$SERVICES_CONFIGURATION_DIR/nginx/{config,www}` oraz
`nginx/ssl/certs` (jeśli istnieje — `|| true`, bo katalog `certs` może nie
być jeszcze wygenerowany) do `$NGINX_DATA`. Root-owe kopiowanie przez
`make_me_sudo`/`unmake_me_sudo` (patrz `functions.d/020_function_process.sh`).

### `configurate_postgres`

Kopiuje `$SERVICES_CONFIGURATION_DIR/postgres/*` (m.in. `init.sql` z
`docker-compose.yaml`) do `$POSTGRES_DATA`.

### `configurate_nexus`

Tworzy `$NEXUS_DATA/etc` (jeśli brak), kopiuje
`$SERVICES_CONFIGURATION_DIR/nexus/etc/*` i nadaje `chown -R 200:200` —
kontener `nexus` w `docker-compose.yaml` jawnie działa jako `user: 200:200`
(niestandardowy UID obrazu `sonatype/nexus3`), więc pliki na hoście muszą
mieć tego samego właściciela, inaczej Nexus nie odpali się w kontenerze.

### `update_sdkman_jdk_certs`

Importuje self-signed certyfikat nginx (`$NGINX_DATA/ssl/nginx.crt`,
wygenerowany przez `prepare_cert` — patrz [[Nginx-Ssl-Setup]]) do `cacerts`
**każdego** JDK zainstalowanego przez sdkman
(`${SDKMAN_DIR:-$HOME/.sdkman}/candidates/java/*`, symlink `current`
pomijany). Bez tego Maven/JVM odrzucają TLS do lokalnego Nexusa
(`certificate_unknown` / `PKIX path building failed`).

Idempotentne: `keytool -delete` (alias `koziolek-nexus`) przed
`-importcert`, więc powtórne wywołanie nie duplikuje wpisu w keystore.
Wymaga wcześniej wygenerowanego certu (`prepare_cert`) i zainstalowanych
JDK przez sdkman — inaczej `log_warn` i `return 1`, bez przerywania reszty
`configurate_services`.

### `configurate_services`

Orkiestrator — woła resztę w konkretnej, nieprzypadkowej kolejności:

```bash
source_if_exists ssl_setup $SERVICES_CONFIGURATION_DIR/nginx/ssl/
source_if_exists key_setup $SERVICES_CONFIGURATION_DIR/nexus/
configurate_postgres
configurate_nginx
prepare_cert           # patrz [[Nginx-Ssl-Setup]]
configurate_nexus
prepare_key             # patrz [[Nexus-Key-Setup]]
update_sdkman_jdk_certs # potrzebuje certu z prepare_cert - stąd na końcu
```

`prepare_cert`/`prepare_key` nie są zdefiniowane w tym pliku —
`source_if_exists` (z `bash_functions.sh`) doczytuje je z sąsiednich
plików dopiero tutaj, więc `configurate_services` musi się uruchomić w tej
samej powłoce co reszta konfiguracji (nie w subshellu), żeby funkcje były
widoczne.

## Testy

`test/unit/test_services_functions.sh` — tylko `update_sdkman_jdk_certs`
(mock `keytool` w PATH: brak certu/katalogu sdkman, import do wielu JDK,
pominięcie JDK bez `cacerts`, log błędu przy nieudanym imporcie,
idempotencja). `configurate_nginx`/`configurate_postgres`/`configurate_nexus`
nie mają dedykowanych testów — to proste kopiowanie plików przez `$SUDO`,
trudne do sensownego zamockowania bez pełnego środowiska Docker.

## Zobacz też

- [[Architecture]] — jak `services/main.sh` wpina się w cztery podsystemy.
- [[Nginx-Ssl-Setup]] — `prepare_cert`, wołane przez `configurate_services`.
- [[Nexus-Key-Setup]] — `prepare_key`, wołane przez `configurate_services`.
