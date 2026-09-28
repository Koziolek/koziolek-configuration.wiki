# `git/hub_functions.sh`

Funkcje integrujące z GitHubem przez `hub` (CLI, nie mylić z `gh`). Tak jak
[[Git-Functions]] — wołane wyłącznie przez `git fun <nazwa>`, dosourcowane
na końcu `git_functions.sh` (`. ${GIT_CONFIGURATION_DIR}/hub_functions.sh`),
whitelistowane w dispatcherze przez prefiks `hub_*`.

## Funkcje

| Funkcja | Alias | Działanie |
|---|---|---|
| `hub_amen` | `git amen-hub` | `git_vomit "$*"` (commit + push), potem `hub pull-request -m "$*"` — jedna komenda: commit → push → PR |
| `hub_merge_pr NUMBER` | `git merge-hub` | wyszukuje PR o podanym numerze (`hub pr list -f %U%n`), przełącza na gałąź domyślną (`git home`), merguje PR, `git push` |

### `hub_merge_pr`

Bez argumentu — `log_man` z instrukcją użycia i `return 1`. Jeśli podany
numer nie pasuje do żadnego otwartego PR — wypisuje listę dostępnych PR-ów
i kończy błędem, zamiast cichego niepowodzenia `hub merge`. Kolejność
kroków: najpierw `git_home` (checkout + pull gałęzi domyślnej — patrz
[[Git-Functions]]), **dopiero potem** `hub merge`, na końcu `git push` —
`hub merge` scala PR w gałąź, na której akurat się jest, więc przełączenie
na gałąź domyślną musi poprzedzać merge, nie następować po nim. Efekt
końcowy: po udanym merge zostajesz na zaktualizowanej gałęzi domyślnej.

## Testy

Brak dedykowanych testów — obie funkcje wołają prawdziwy `hub` (sieć,
uwierzytelnienie GitHub), trudne do zamockowania sensownie bez integracji
z realnym repo.

## Zobacz też

- [[Git-Functions]] — mechanizm `git fun`, whitelist `git_*`/`hub_*`.
- [[Git-Aliases]] — `amen-hub`/`merge-hub` w pełnej tabeli aliasów.
