# `bash/functions.d/085_function_text.sh`

Cztery czyste funkcje transformacji tekstu, bez zależności od reszty
repo (poza konwencją `local input="$*"`). Główny konsument:
`git_new_branch` (patrz [[Git-Functions]]) — budowa nazwy gałęzi z
dowolnego tekstu wpisanego przez użytkownika.

## Funkcje

| Funkcja | Robi | Przykład |
|---|---|---|
| `to_ascii STR` | usuwa znaki diakrytyczne (`iconv -f utf8 -t ascii//TRANSLIT`) | `żółć` → `zolc` |
| `to_kebab_case STR` | lowercase, spacje → `-`, trim brzegowych `-` | `Nowa Funkcja` → `nowa-funkcja` |
| `to_dot_case STR` | jak wyżej, ale spacje → `.` | `Nowa Funkcja` → `nowa.funkcja` |
| `remove_special STR` | usuwa wszystko poza `a-zA-Z0-9 _-` | `foo@bar!` → `foobar` |

`git_new_branch` łączy trzy z nich w łańcuch: `to_ascii` → `remove_special`
→ `to_kebab_case`, żeby dowolny tytuł (z polskimi znakami, interpunkcją)
zamienić na bezpieczną nazwę gałęzi git.

## Zobacz też

- [[Git-Functions]] — `git_new_branch`, główny konsument.
