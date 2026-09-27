# Przykład: setup nowego projektu git z hookami z `git/hook/`

Cel: nowy projekt dostaje infrastrukturę wielu hooków na jeden typ
(`pre-commit`, `commit-msg`...) plus wybrane gotowe skrypty z repo
(walidacja conventional commits, blokada commitów na gałąź domyślną).

## 1. Zainicjuj repo z multi-hookami

```bash
cd ~/workspace/moj-nowy-projekt
git i
```

`git i` (`git_init` z [[Git-Functions]]) pyta o nazwę projektu
(`project.name` — używane potem przez `git_new_branch`, patrz
[[Git-Functions]]) i o zgodę na multi-hooki. Na "tak":
`git_init_multi_hooks` kopiuje [[Git-Hook-Multihooks-Template]] do
`.git/hooks/<typ>` dla **każdego** standardowego typu hooka i tworzy
puste katalogi `.git/hooks/<typ>.d/`.

Bez `git i` (repo już istnieje): sam multi-hook dispatcher da się
zainstalować niezależnie, wywołując `git_init_multi_hooks` bezpośrednio z
powłoki (patrz [[Git-Functions]]).

## 2. Dodaj gotowe skrypty z repo

```bash
cp ~/.koziolek-configuration/git/hook/conventional-commit.sh \
   .git/hooks/commit-msg.d/10-conventional-commit.sh
chmod +x .git/hooks/commit-msg.d/10-conventional-commit.sh

cp ~/.koziolek-configuration/git/hook/no-main-commit.sh \
   .git/hooks/pre-commit.d/10-no-main-commit.sh
chmod +x .git/hooks/pre-commit.d/10-no-main-commit.sh
```

Dostępne gotowe skrypty (jeden na typ hooka, opisane osobno):

- [[Git-Hook-Conventional-Commit]] — `commit-msg`, **ostrzega** (nie
  blokuje domyślnie) o niepoprawnym formacie wiadomości.
- [[Git-Hook-No-Main-Commit]] / [[Git-Hook-No-Dev-Commit]] — `pre-commit`,
  blokuje commity na gałąź domyślną / `developer`.
- [[Git-Hook-Add-Branch-To-Commit-Msg]] — `prepare-commit-msg`, dopisuje
  nazwę gałęzi do wiadomości.

## 3. Dodaj własny skrypt

```bash
cat > .git/hooks/pre-push.d/10-run-tests.sh <<'EOF'
#!/usr/bin/env bash
mvn test
EOF
chmod +x .git/hooks/pre-push.d/10-run-tests.sh
```

Prefiks numeryczny (`10-`, `20-`...) kontroluje kolejność w danym
katalogu `.d/` — ten sam wzorzec co `bash/functions.d/NNN_*.sh`.

## Sprawdzenie

```bash
git commit -m "zla wiadomosc bez formatu"
# -> commit-msg.d/10-conventional-commit.sh ostrzega, ale przechodzi (exit 0 domyślnie)

git co master && touch x && git add x && git commit -m "test"
# -> pre-commit.d/10-no-main-commit.sh blokuje: "no commits to master"
```

## Zobacz też

- [[Git-Hook-Multihooks-Template]] — mechanizm dispatchera.
- [[Git-Functions]] — `git_init`/`git_init_multi_hooks`.
- [[Git-Aliases]] — `i` = `fun git_init`.
