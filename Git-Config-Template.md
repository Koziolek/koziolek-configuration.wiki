# `git/templates/git_config.template`

Szablon **globalnej** konfiguracji git (`~/.gitconfig`). Renderowany do
`$HOME/.gitconfig.generated` przez `git/main.sh` — sourcowane przy starcie
powłoki, opisane w [[Architektura|Architecture]].

## Model: stub + generated

```
[include]
	path = $GIT_CONFIGURATION_DIR/aliases
[user]
	email = ...
	name = ...
[push]
	default = simple
[core]
	autocrlf = input
	editor = "vim "
	excludesfile = $GIT_CONFIGURATION_DIR/ignores
[color]
	ui = auto
[init]
	defaultBranch = master
[diff]
	external = difft
[rerere]
	enabled = true
[credential]
	helper = store
```

`git/main.sh` renderuje ten szablon (`envsubst '$GIT_CONFIGURATION_DIR'`)
do `$HOME/.gitconfig.generated` **przy każdym starcie powłoki**, jeśli
szablon w repo jest nowszy niż wygenerowany plik — ten plik **nigdy** nie
jest edytowany ręcznie, więc wolno go swobodnie nadpisywać.

`$HOME/.gitconfig` to osobny, mały **"stub"** z jednym wpisem:

```
[include]
	path = /home/user/.gitconfig.generated
```

Tworzony **tylko raz**, gdy nie istnieje. Dzięki temu:

- `git config --global user.name "..."` uruchomione ręcznie zapisuje się
  do **stuba** (`~/.gitconfig`), nie do `.generated` — git zawsze zapisuje
  do ostatniego pliku w łańcuchu include przy operacjach `--global`.
- Ręczne zmiany **przeżywają aktualizacje repo** — kolejny `git pull` w
  `koziolek-configuration` i restart powłoki nadpisuje tylko
  `.gitconfig.generated`, nigdy stuba.

Ten sam wzorzec (stub nietykalny przez automatyzację + generowany plik
swobodnie nadpisywany) wykorzystują moduły podpisywania commitów
(`gpg_git_setup`/`ssh_sk_git_setup` z `bash/functions.d/155_.../156_...`) —
ich `git config --global signingkey/gpgsign` też lądują w stubie, nie w
tym szablonie.

`excludesfile` wskazuje na `git/ignores` w repo (globalny `.gitignore` dla
wszystkich projektów), `diff.external = difft` — difftastic zamiast
domyślnego `diff` (instalowany przez `cargo install --locked difftastic`,
patrz [[Architektura|Architecture]]).

## Migracja ze starego modelu

Repo w wersji sprzed tego modelu regenerowało **cały** `~/.gitconfig`
bezpośrednio z szablonu przy każdym starcie — każda ręczna zmiana ginęła
przy następnym starcie powłoki. Migracja: [[Git-Migrate-Gitconfig]].

## Zobacz też

- [[Git-Migrate-Gitconfig]] — jednorazowa migracja ze starego modelu.
- [[Git-Aliases]] — plik dołączany przez `[include]` na górze tego szablonu.
- [[Architektura|Architecture]] — gdzie w kolejności ładowania mieści się `git/main.sh`.
