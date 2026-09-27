# `git/hook/no-main-commit.sh`

Hook typu **`pre-commit`** — blokuje commity bezpośrednio na gałąź
domyślną (main/master). Instalacja: skopiuj do `.git/hooks/pre-commit.d/`
(patrz [[Git-Hook-Multihooks-Template]]).

## Jak wykrywa gałąź domyślną

```bash
MAIN_BRANCH=$(git config main.branch 2>/dev/null \
  || git symbolic-ref refs/remotes/origin/HEAD 2>/dev/null | sed 's|refs/remotes/origin/||' \
  || echo "main")
```

Kolejność: jawny override `git config main.branch` → wykrycie z
`origin/HEAD` (to samo źródło co `git_home`/`git_exterminatus`, patrz
[[Git-Functions]]) → fallback `"main"`, gdyby oba wcześniejsze zawiodły
(np. brak zdalnego). Jeśli bieżąca gałąź to wykryta gałąź domyślna —
wypisuje komunikat i `exit 1`, co przerywa commit.

## Zobacz też

- [[Git-Hook-No-Dev-Commit]] — analogiczny hook, ale dla gałęzi `developer`
  (sztywno zakodowanej, bez auto-detekcji).
- [[Git-Hook-Multihooks-Template]] — mechanizm instalacji.
