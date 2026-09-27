# `bash/functions.d/040_function_docker.sh`

Helpery do sprawdzania i uruchamiania usług Docker Compose. Silnik
kontenerów bierze z `${DOCKER_CLI:-docker}` (patrz [[Bash-Exports]],
nadpisywane przez [[Konteksty|Contexts]] na `podman` dla Vanilla OS), nie z
gołego `docker`.

## Funkcje

### `check_docker_compose_availability`

Sprawdza, czy `$DOCKER_COMPOSE` jest ustawione i faktycznie działa
(`$DOCKER_COMPOSE version`). **Nie jest eksportowana** (brak w bloku
`export -f` na końcu pliku) — w przeciwieństwie do pozostałych czterech
funkcji tego pliku. Dostępna tylko w powłoce, która ją zdefiniowała.

### `check_container_status NAZWA`

`docker inspect --format='{{.State.Status}}' NAZWA` — kolorowany wynik
(`$C_GREEN` dla istniejącego, `$C_PURPLE` dla nieistniejącego kontenera).

### `check_compose_status [PLIK]`

`$DOCKER_COMPOSE -f PLIK ps` (domyślnie `docker-compose.yaml` w bieżącym
katalogu — patrz `services/docker/docker-compose.yaml`, konsumowany przez
moduł opisany w [[Services-Functions]]).

### `check_all_services_healthy [PLIK]`

Iteruje usługi z `$DOCKER_COMPOSE config --services`, dla każdej sprawdza
faktyczny status kontenera (`inspect --format='{{.State.Status}}'`, nie
tylko `docker compose ps`) — usługa bez działającego kontenera albo ze
statusem innym niż `running` trafia na listę `failed_services`. Zwraca `0`
tylko gdy lista jest pusta.

### `start_compose_services [PLIK]`

`$DOCKER_COMPOSE -f PLIK up -d`, z jawnym sprawdzeniem kodu wyjścia i
komunikatem sukces/porażka.

## Zobacz też

- [[Bash-Exports]] — `DOCKER_CLI`/`DOCKER_COMPOSE`, skąd te funkcje je biorą.
- [[Konteksty|Contexts]] — `vanilla.sh` nadpisuje `DOCKER_CLI` na `podman`.
- [[Services-Functions]] — `docker-compose.yaml`, który te funkcje odpytują.
