# `git/hook/no-dev-commit.sh`

Hook typu **`pre-commit`** — blokuje commity bezpośrednio na gałąź o
sztywno zakodowanej nazwie `developer`. Instalacja: skopiuj do
`.git/hooks/pre-commit.d/` (patrz [[Git-Hook-Multihooks-Template]]).

## Różnica względem `no-main-commit.sh`

[[Git-Hook-No-Main-Commit]] auto-wykrywa gałąź domyślną (`git config
main.branch` → `origin/HEAD` → fallback `main`). Ten hook **nie** wykrywa
nic — porównuje bieżącą gałąź (`git rev-parse --abbrev-ref HEAD`) wprost
do literału `"developer"`. Użyj go tylko w repo, które faktycznie ma taką
gałąź integracyjną; w repo bez gałęzi `developer` jest po prostu
no-opem (nigdy nie trafi w warunek).

## Zobacz też

- [[Git-Hook-No-Main-Commit]] — analogiczny hook z auto-detekcją gałęzi domyślnej.
- [[Git-Hook-Multihooks-Template]] — mechanizm instalacji.
