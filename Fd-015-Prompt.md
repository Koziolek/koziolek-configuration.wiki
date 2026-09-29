# `bash/functions.d/015_function_prompt.sh`

Nazwa pliku sugeruje PS1, ale zawartość to dwie funkcje **interaktywnego
pytania o potwierdzenie** (y/n) — "prompt" w znaczeniu "pytanie do
użytkownika w terminalu", nie prompt powłoki (`PS1` ustawiane jest w
[[Bash-Exports]], nie tutaj).

## Funkcje

### `yes_or_no [DOMYŚLNA]`

### `are_you_sure [DOMYŚLNA]`

Identyczna implementacja, różny tekst pytania (`are_you_sure` dokleja
"Are you sure?"). `DOMYŚLNA` (`y` albo `n`, domyślnie `n`) decyduje, która
opcja jest wielką literą w prompcie (`[Y/n]` vs `[y/N]`) i co się stanie
przy samym Enter. Pętla `while ! $valid` powtarza pytanie (przez `log_man`),
dopóki odpowiedź nie pasuje do `y|yes|n|no` (case-insensitive przez
`${response,,}`). Wynik wypisywany przez `echo` — wołający przechwytuje
przez `$(...)`, np. `ars=$(are_you_sure 'n')`.

Konsumenci: `git_init` (patrz [[Git-Functions]]) — potwierdzenie pustej
nazwy projektu; `refresh_apt_gpg_keys` (patrz [[Fd-096-Apt-Trust]]) —
potwierdzenie importu klucza GPG przed zaufaniem mu.

## Zobacz też

- [[Git-Functions]] — `git_init`, konsument `are_you_sure`.
- [[Fd-096-Apt-Trust]] — `refresh_apt_gpg_keys`, konsument `are_you_sure`.
