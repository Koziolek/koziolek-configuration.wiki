# `git/aliases`

Plik `[alias]` w formacie gitconfig, dołączany przez `[include]` z
[[Git-Config-Template]] (`path = $GIT_CONFIGURATION_DIR/aliases`) — czyli
działa w każdym repo na maszynie, nie tylko w tym.

## Mechanizm `fun`

```
fun = "! SUPPRESS_SOURCING=1 bash -i \"$GIT_FUNCTIONS\""
```

Bazowy alias, na którym stoi cała reszta wywołań funkcji — szczegóły w
[[Git-Functions]] ("Mechanizm `git fun`"). Aliasy poniżej, które wołają
`fun <nazwa>`, są cienkimi nakładkami na funkcje z [[Git-Functions]]/
[[Hub-Functions]].

## Pełna tabela

| Alias | Polecenie |
|---|---|
| `i` | `fun git_init` |
| `st` | `status` |
| `ci` | `commit` |
| `br` | `branch` |
| `co` | `checkout` |
| `cl` | `clone` |
| `df` | `diff` |
| `lg` | `log -p` |
| `rbc` | `rebase --continue` |
| `rba` | `rebase --abort` |
| `who` | `shortlog -s --` |
| `push-upstream` | push bieżącej gałęzi z ustawieniem `-u origin` |
| `slow-merge` | `merge --no-commit --no-ff` |
| `single-push` | push bieżącej gałęzi (bez `-u`) |
| `new-branch` | `checkout -b` |
| `delete-branch` | `branch -D` |
| `origin-info` | `remote show origin` |
| `log-oneline` | `log --pretty=oneline` |
| `log-withtime` | `log --pretty=format:'%h - %an, %ar : %s'` |
| `count-commits` | `shortlog -s -n` |
| `unstage` | `reset HEAD` |
| `compress` | `gc --prune=now` |
| `lasttag` | `describe --tags --abbrev=0` |
| `cm` | `checkout master` |
| `rh` | `reset --hard` |
| `cln` | `clean -d -f` |
| `ss` | `stash save` |
| `sa` | `stash apply` |
| `la` | `config --get-regexp alias` (lista wszystkich aliasów) |
| `nb` / `nv` / `nf` / `ne` | `fun git_new_feature_branch` / `_version_` / `_fix_` / `_experimental_` |
| `mrg <branch>` | merguje `<branch>` do bieżącej (checkout → pull → checkout z powrotem → merge) |
| `go <prefix> <slug>` | `checkout <prefix>/<project.name>-<slug>` |
| `vomit` | `fun git_vomit` |
| `bleeh` | `fun git_bleeh` |
| `mgo <nazwa>` | merguje bieżącą gałąź do nowej `feature/<project.name>-<nazwa>` |
| `fuck` | `reset --soft HEAD~` |
| `lsd` | `log --oneline --graph --decorate` |
| `p` | `pull --prune` |
| `exterminatus` | `fun git_exterminatus` |
| `armageddon` | `fun git_armageddon` |
| `home` | `fun git_home` |
| `clean-home` | `home` + `exterminatus` |
| `cbr` | `fun git_current_branch` |
| `merge-hub` | `fun hub_merge_pr` |
| `amen-hub` | `fun hub_amen` |

Aktualna, kanoniczna lista: `git la` w dowolnym repo (czyta bezpośrednio z
gitconfig, więc nie rozjedzie się z tą stroną przy przyszłych zmianach).

## Zobacz też

- [[Git-Functions]] — implementacja aliasów wołających `fun <nazwa>`.
- [[Hub-Functions]] — `merge-hub`/`amen-hub`.
- [[Git-Config-Template]] — skąd ten plik jest dołączany.
