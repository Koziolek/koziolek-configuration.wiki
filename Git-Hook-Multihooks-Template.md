# `git/hook/multihooks-template.sh`

Dispatcher pozwalający na **wiele skryptów na jeden typ hooka gita**
(natywnie git obsługuje tylko jeden plik na hook). Instalowany przez
`git_init_multi_hooks` (patrz [[Git-Functions]], wołane przez `git i`).

## Jak działa

Ten sam plik kopiowany jest do `.git/hooks/<nazwa-hooka>` dla **każdego**
standardowego typu hooka (`pre-commit`, `commit-msg`, `pre-push`, ...).
Wewnątrz rozpoznaje, który to hook, po własnej nazwie pliku:

```bash
hook_type=${BASH_SOURCE##*/}
```

Dla rozpoznanego typu: czyta stdin do zmiennej (`IFS= read -rd '' stdin`,
bo niektóre hooki — np. `pre-push` — dostają dane przez stdin, nie tylko
argumenty), znajduje wszystkie pliki w `.git/hooks/<nazwa-hooka>.d/`
(`shopt -s nullglob` — pusty katalog nie wygeneruje literału `*`), i
uruchamia po kolei każdy **wykonywalny** (`-x`) plik, przekazując mu
oryginalne argumenty (`"$@"`) i ten sam stdin (`<<<"$stdin"`).
Jeśli którykolwiek podskrypt zwróci błąd — dispatcher kończy z kodem `2`
(przerywa operację gita), nie próbuje uruchomić pozostałych.

Pusty katalog `.d/` (brak żadnych podskryptów) → dispatcher wypisuje
informację i kończy sukcesem (`exit 0`) — instalacja infrastruktury sama w
sobie niczego nie blokuje.

## Dodawanie własnego hooka

```bash
# po `git i` (albo ręcznym git_init_multi_hooks) katalogi .d/ już istnieją
cp mój-skrypt.sh .git/hooks/pre-commit.d/10-moj-skrypt.sh
chmod +x .git/hooks/pre-commit.d/10-moj-skrypt.sh
```

Prefiks numeryczny w nazwie pliku (jak w `bash/functions.d/`) kontroluje
kolejność uruchamiania w danym katalogu `.d/` — pliki wykonywane są w
kolejności alfabetycznej.

## Skrypty hooków gotowe do użycia w repo

- [[Git-Hook-Conventional-Commit]] — `commit-msg`
- [[Git-Hook-No-Main-Commit]] — `pre-commit`
- [[Git-Hook-No-Dev-Commit]] — `pre-commit`
- [[Git-Hook-Add-Branch-To-Commit-Msg]] — `prepare-commit-msg`

## Zobacz też

- [[Git-Functions]] — `git_init_multi_hooks`, `git_init` (`git i`).
