# Przykład: przełączanie tożsamości git (praca/prywatne) per-repozytorium

Cel: różne repo używają różnego `user.name`/`user.email` (i opcjonalnie
`project.name`) — bez ręcznego `git config` w każdym z osobna.

## 1. Pierwsze uruchomienie — utworzenie pliku profili

```bash
cd ~/workspace/jakis-projekt
git_context
```

Bez istniejącego `~/.config/git-context` — `git_context` **oferuje**
utworzenie pliku z profilem `default` (pyta o imię/nazwisko i email
interaktywnie).

## 2. Dopisz kolejne profile

```bash
git_context -a
# -> Nazwa nowego profilu: praca
# -> Imię i nazwisko: Jan Kowalski
# -> Email: jan.kowalski@firma.pl
```

Plik `~/.config/git-context` (format INI):

```ini
[default]
name  = Jan Kowalski
email = jan@example.com

[praca]
name  = Jan Kowalski
email = jan.kowalski@firma.pl
```

## 3. Użycie w konkretnym repo

```bash
cd ~/workspace/projekt-z-pracy
git_context
```

Pokazuje bieżącą konfigurację repo, potem numerowane menu profili:

```
 1) default              Jan Kowalski <jan@example.com>
 2) praca                Jan Kowalski <jan.kowalski@firma.pl>
Wybierz kontekst (0 wyjście) [1-2]: 2
```

Ustawia **lokalnie** (`git config`, bez `--global`) `user.name`/
`user.email`, a dodatkowo pyta o nazwę projektu (`project.name` —
domyślnie nazwa katalogu) i ustawia ją też lokalnie. `project.name` jest
tą samą zmienną, której czyta `git_new_branch` do prefiksowania nazw
gałęzi (patrz [[Git-Functions]]).

## Weryfikacja

```bash
git config --local --list
# -> user.name=Jan Kowalski
# -> user.email=jan.kowalski@firma.pl
# -> project.name=projekt-z-pracy
```

To nie koliduje z globalną konfiguracją w
[[Git-Config-Template]]/`~/.gitconfig` — ustawienie lokalne w repo ma
pierwszeństwo przed globalnym.

## Zobacz też

- [[Fd-110-Git-Context]] — pełna dokumentacja funkcji.
- [[Git-Functions]] — `git_project_name`, konsument `project.name`.
