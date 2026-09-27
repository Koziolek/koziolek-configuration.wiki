# `bash/functions.d/110_git-context.sh`

`git_context` — interaktywne przełączanie `user.name`/`user.email`/
`project.name` w **lokalnej** konfiguracji repo (`git config` bez
`--global`), sterowane plikiem `~/.config/git-context`.

## Plik konfiguracyjny

```ini
[work]
name  = Jan Kowalski
email = jan.kowalski@firma.pl

[personal]
name  = janek99
email = janek@example.com
```

Parsowany ręcznie (regex na `\[nazwa\]`/`name = `/`email = `), nie przez
`git config --file` — bo to nie jest plik w formacie gitconfig, tylko
prosty własny INI.

## Użycie

```bash
git_context           # interaktywny wybór profilu + konfiguracja repo
git_context -a         # dopisz nowy profil do pliku konfiguracyjnego
git_context -h         # pomoc
```

Bez pliku konfiguracyjnego — `git_context` (bez `-a`) **oferuje jego
utworzenie** interaktywnie (profil `default`); `git_context -a` bez
istniejącego pliku odmawia (`log_error`, trzeba najpierw odpalić bez `-a`).

Przebieg (bez `-a`): waliduje, że bieżący katalog jest repo git → parsuje
plik → pokazuje bieżącą konfigurację (`user.name`/`user.email`/
`project.name`) → menu numerowane do wyboru profilu → `git config
user.name`/`user.email` z wybranego profilu → **dodatkowo** pyta o nazwę
projektu (domyślnie nazwa katalogu repo) i ustawia `git config
project.name` — ta sama zmienna, której czyta `git_project_name` w
[[Git-Functions]] (prefiks gałęzi, `git_new_branch`).

Cała logika w funkcjach lokalnych `_gc_*` wewnątrz `git_context` (menu,
parsowanie, walidacja, zapis) — nic nie wycieka do globalnej przestrzeni
nazw poza samą `git_context`.

## Zobacz też

- [[Git-Functions]] — `git_project_name` czyta `project.name` ustawione
  tutaj.
- [[Git-Config-Template]] — globalna (nie per-repo) konfiguracja
  `user.name`/`user.email` — `git_context` nadpisuje ją **lokalnie**, w
  konkretnym repo.
