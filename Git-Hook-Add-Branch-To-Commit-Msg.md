# `git/hook/add-branch-to-commit-msg.sh`

Hook typu **`prepare-commit-msg`** — dopisuje nazwę bieżącej gałęzi na
początek wiadomości commita. Instalacja: skopiuj do
`.git/hooks/prepare-commit-msg.d/` (patrz [[Git-Hook-Multihooks-Template]]).

## Argumenty

Git wywołuje `prepare-commit-msg` z `$1` = ścieżka do pliku z wiadomością,
`$2` = źródło wiadomości (`message`/`template`/`merge`/`squash`/`commit`).
Ten hook czyta oba:

```bash
COMMIT_FILE=$1
COMMIT_SOURCE=$2
```

## Zabezpieczenia przed zdublowaniem/zaśmieceniem

1. **Pomija merge/squash** (`case "$COMMIT_SOURCE" in merge|squash) exit 0
   ;; esac`) — git sam generuje sensowny opis dla tych commitów, dopisanie
   nazwy gałęzi tylko by przeszkadzało.
2. **Nie dubluje prefiksu** — sprawdza, czy pierwsza linia już zaczyna się
   od `"$BRANCH "`, zanim cokolwiek dopisze. Bez tego `git commit --amend`
   dokładałby kolejną kopię nazwy gałęzi przy każdym uruchomieniu.
3. Zapis przez plik tymczasowy + `mv` (nie `sed -i` na oryginale) — ten sam
   ostrożny wzorzec co w [[Nexus-Key-Setup]] (`prepare_key`), choć tu
   powód jest inny (atomowość zapisu, nie ukrywanie sekretu w `argv`).

## Zobacz też

- [[Git-Functions]] — `git_commit_message_prefix` robi coś podobnego
  (prefiks z nazwy gałęzi), ale jako `feat:`/`fix:`/... w `git_vomit`, nie
  jako osobny hook doklejający samą nazwę gałęzi.
- [[Git-Hook-Multihooks-Template]] — mechanizm instalacji.
