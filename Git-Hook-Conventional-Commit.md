# `git/hook/conventional-commit.sh`

Hook typu **`commit-msg`** — waliduje, czy wiadomość commita spełnia
[Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/#summary).
Instalacja: skopiuj do `.git/hooks/commit-msg.d/` (patrz
[[Git-Hook-Multihooks-Template]]).

## Reguła

```
^(build|chore|ci|docs|feat|fix|perf|refactor|revert|style|test)(\([a-z \-]+\))?!?: .+$
```

Dozwolone typy: `build`, `chore`, `ci`, `docs`, `feat`, `fix`, `perf`,
`refactor`, `revert`, `style`, `test`. Opcjonalny scope w nawiasie
(`feat(login): ...`), opcjonalny `!` przed dwukropkiem (breaking change),
wymagana treść po `: `.

Git przekazuje ścieżkę do pliku z wiadomością jako `$1` — hook czyta go
(`cat "$1"`), nie samą treść jako argument.

## Ważne: domyślnie tylko ostrzega, nie blokuje

```bash
exit 0
```

Zawsze kończy się `exit 0`, **nawet gdy commit nie pasuje** do wzorca —
wypisuje czerwony komunikat z przykładem i linkiem do specyfikacji, ale nie
przerywa commita. Komentarz w kodzie wprost mówi: *"Change this line to
exit 1 make this hook blocking"*. Domyślne zachowanie to więc **miękkie
przypomnienie**, nie twardy gate — świadoma decyzja, żeby nie blokować
commitów w repo, które jeszcze nie ma pełnej dyscypliny conventional
commits.

## Zobacz też

- [[Git-Hook-Multihooks-Template]] — mechanizm instalacji, `.d/` katalogi.
- [[Git-Functions]] — `git_commit_message_prefix` generuje kompatybilny
  prefiks (`feat:`/`fix:`/...) automatycznie z nazwy gałęzi, niezależnie od
  tego hooka.
