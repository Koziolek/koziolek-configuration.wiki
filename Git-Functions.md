# `git/git_functions.sh`

Funkcje wywoływane wyłącznie przez alias `git fun <nazwa>` (patrz
[[Git-Aliases]]), **nie** przez zwykłą powłokę. Plik zaczyna się od
komentarza wprost to zaznaczającego: *"Functions for git alias usage only.
Should not be exported or exposed to normal shell."* — stąd brak
`export -f` na dole (inaczej niż w `bash/functions.d/`, patrz
[[Architektura]]).

## Mechanizm `git fun`

```
fun = "! SUPPRESS_SOURCING=1 bash -i \"$GIT_FUNCTIONS\""
```

`git fun nazwa arg1 arg2` odpala ten plik jako **osobny proces** bash
(`$GIT_FUNCTIONS` = `git/git_functions.sh`, eksportowane w `git/main.sh`).
`SUPPRESS_SOURCING=1` zapobiega ponownemu załadowaniu całej konfiguracji
bash w tym podprocesie (uniknięcie rekurencji/narzutu). Na końcu pliku jest
dispatcher:

```bash
if [[ "${BASH_SOURCE[0]}" == "${0}" ]]; then
  if declare -f "$1" > /dev/null && [[ "$1" == git_* || "$1" == hub_* ]]; then
    "$@"
  else
    log_error "Nieznana funkcja: '$1' ..."
    exit 1
  fi
fi
```

**Dlaczego whitelist `git_*`/`hub_*`, nie `"$@"` wprost:** bez tej kontroli
`git fun <cokolwiek>` uruchamiałoby dowolne polecenie systemowe podane po
`fun` — whitelist ogranicza to do zadeklarowanych funkcji tego pliku i
`hub_functions.sh` (patrz [[Hub-Functions]], dosourcowany na końcu).
Warunek `BASH_SOURCE[0] == $0` sprawia, że dispatcher odpala się tylko przy
bezpośrednim wykonaniu (tak jak robi to alias `fun`), nie przy sourcowaniu
(np. przez testy jednostkowe, które chcą tylko definicji funkcji).

## Funkcje publiczne (`git fun <nazwa>`)

| Funkcja | Alias | Działanie |
|---|---|---|
| `git_current_branch` | `git cbr` | nazwa bieżącej gałęzi (`symbolic-ref`, fallback `rev-parse --short HEAD` dla detached HEAD) |
| `git_project_name` | — | czyta `git config project.name` (ustawiane przez `git_init`) |
| `git_delete_merged_remote` | — | kasuje zdalne gałęzie już zmergowane do gałęzi domyślnej |
| `git_exterminatus` | `git exterminatus` | `git_delete_merged_remote` + `git p` + kasuje lokalne gałęzie oznaczone `[gone]` przez `git br -vv` |
| `git_home` | `git home` | checkout + pull gałęzi domyślnej (`refs/remotes/origin/HEAD`) |
| `git_init_multi_hooks` | (część `git_init`) | instaluje dispatcher [[Git-Hook-Multihooks-Template]] dla **wszystkich** standardowych typów hooków |
| `git_init` | `git i` | `git init` + pyta o nazwę projektu (`project.name`) + opcjonalnie `git_init_multi_hooks` |
| `git_new_branch [feature\|version\|fix\|experimental] słowa...` | — | bazowa funkcja tworząca gałąź (patrz niżej) |
| `git_new_feature_branch` / `_version_` / `_fix_` / `_experimental_` | `git nb`/`nv`/`nf`/`ne` | cienkie wrappery na `git_new_branch <typ>` |
| `git_commit_message_prefix` | — | wyprowadza prefiks conventional-commit (`feat:`/`fix:`/`ver:`/`exp:` + numer ticketu) z nazwy gałęzi |
| `git_vomit` | `git vomit` | commit + push z treścią z `commit-message.txt` (patrz niżej) |
| `git_bleeh` | `git bleeh` | jak `git_vomit`, ale najpierw squashuje wszystkie commity gałęzi w jeden |
| `git_armageddon` | `git armageddon` | **nieodwracalnie** kasuje historię gałęzi, zastępuje jednym commitem, force-push (patrz niżej) |

### `git_new_branch`

Buduje nazwę gałęzi z argumentów: `to_ascii` → `remove_special` →
`to_kebab_case` (funkcje z `bash/functions.d/085_function_text.sh`),
dokleja prefiks `project.name` (jeśli ustawiony przez `git_init`), dokleja
typ (`feature/`, `fix/`, `version/`, `experimental/`), robi `git pull`,
`git co -b <nazwa>`, `git push -u origin <nazwa>` — nowa gałąź istnieje
lokalnie i zdalnie od razu po utworzeniu.

### `git_vomit` / `git_bleeh` i `commit-message.txt`

Obie funkcje czerpią treść commita z pliku `commit-message.txt` w katalogu
roboczym (w `git/ignores`, więc nigdy nie trafia do repo). Prywatny helper
`__git_prepare_commit_file`:

- **Z argumentami** (`git vomit "tekst"`): wstawia `<prefiks> tekst` jako
  pierwszą linię pliku i commituje.
- **Bez argumentów**: używa istniejącej treści pliku (pusty plik → błąd),
  dokleja prefiks do pierwszej linii, jeśli go tam jeszcze nie ma.
- Potwierdzenie `[T/n]` przed commitem — pomijane, gdy `GIT_ASSUME_YES=1`
  (domyślne, ustawiane w `git/main.sh`) albo flaga `-y`/`--yes`. W trybie
  nieinteraktywnym (`! -t 0`) bez zgody na auto-akceptację funkcja **odmawia
  działania** zamiast zgadywać.

**Pre-check „brak zmian”.** Obie funkcje zaczynają od `git status
--porcelain` (staged + unstaged + untracked, bo i tak idzie `git add .`).
Brak zmian → `INFO: Brak zmian` i **zamiast błędu o pustym
`commit-message.txt`** (ani dopisywania czegokolwiek do pliku) sprawdzane są
niewypchnięte commity (`git rev-list --count @{u}..HEAD`; brak upstreamu =
gałąź jeszcze niepushowana, więc też push):

- są → zwykły `git push -u origin <gałąź>` — także w `git_bleeh`, **bez**
  `--force-with-lease`, bo historii nie przepisywano,
- nie ma → koniec z kodem 0.

Są zmiany → działanie jak opisano wyżej. Helpery (niewyeksportowane):
`__git_has_changes_or_push`, `__git_has_unpushed`.

Po udanym `git ci` plik jest czyszczony do zera bajtów (`: > plik`).
`git_bleeh` dodatkowo robi `git reset --soft HEAD~<liczba commitów
gałęzi>` przed commitem — stąd "squash" całej gałęzi w jeden commit, potem
`--force-with-lease` zamiast zwykłego push (przy braku zmian patrz pre-check
wyżej).

### `git_armageddon`

Kasuje **całą historię** bieżącej gałęzi i zastępuje jednym commitem ze
stanu working tree, `git push --force`. Zabezpieczenia przed odpaleniem:

- working tree musi być czyste — `git diff --quiet` + `git diff --cached
  --quiet` (śledzone pliki bez zmian, staged i unstaged); **UWAGA:** to nie
  obejmuje plików untracked — funkcja nie sprawdza `git status --porcelain`,
  więc untracked pliki (w tym przypadkowo leżący sekret) mogą trafić do
  nowej "czystej" historii, jeśli commit początkowy robi `git add -A` bez
  `.gitignore` je wykluczającego,
- odmawia na detached HEAD,
- tworzy lokalny branch `backup-old-history` (nie push'owany) przed
  operacją — wycofanie opisane w komunikacie funkcji po zakończeniu,
- domyślnie **nie** force-pushuje tagów (`-t` włącza to jawnie) — ostrzega,
  że tagi wskazujące starą historię przeżyją force-push gałęzi, chyba że
  usunięte osobno,
- bez `-y`/`GIT_ASSUME_YES=1` wymaga wpisania dosłownie `"tak"` (nie samego
  Enter) — wyższa bariera niż `[T/n]` w `git_vomit`, bo operacja jest
  nieodwracalna po stronie zdalnej.

## Testy

`test/unit/test_git_functions.sh`.

## Zobacz też

- [[Fd-005-Messages]] — komunikaty `git.*` (całe `git_functions.sh` używa kluczy `messages.<LANG>.sh`).
- [[Hub-Functions]] — `hub_amen`/`hub_merge_pr`, dosourcowane na końcu tego pliku.
- [[Git-Aliases]] — pełna tabela `git <alias>` → `git fun <funkcja>`.
- [[Git-Hook-Multihooks-Template]] — instalowane przez `git_init_multi_hooks`.
