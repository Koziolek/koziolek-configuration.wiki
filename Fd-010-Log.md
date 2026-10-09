# `bash/functions.d/010_function_log.sh`

Logowanie — jedyny akceptowalny sposób wypisywania komunikatów w tym repo
(konwencja z `CLAUDE.md`: *"Loguj przez `log_info`/`log_error`/`log_warn`/
`log_man`, a nie przez `echo`"*). Ładowany wcześnie (prefiks `010`), więc
dostępny dla niemal wszystkich pozostałych modułów `functions.d/`.

## Funkcje

| Funkcja | Poziom | Kolor |
|---|---|---|
| `log_debug MSG` | debug | `$C_BLUE` |
| `log_info MSG` | info | `$C_GREEN` |
| `log_warn MSG` | warn | `$C_ORANGE` |
| `log_error MSG` | error | `$C_RED` + **`print_stack_trace`** |
| `log_man MSG` | man (dokumentacja/pomoc, bez prefiksu poziomu) | brak koloru prefiksu |

Każda `log_<poziom>` składa gotowy komunikat i przekazuje go do
`log_message <poziom> "$msg"`.

### Klucze komunikatów (i18n)

Pierwszy argument będący **kluczem własnej tablicy** poziomu
(`MSG_INFO`/`MSG_WARN`/`MSG_ERROR`/`MSG_DEBUG`/`MSG_MAN`, `log_warn` →
`MSG_WARN`) jest szablonem `printf`, a reszta argumentów to wartości
placeholderów:

```bash
log_warn install_lib.no_access "$url"   # szablon z messages.<LANG>.sh
log_info "dowolny dosłowny tekst"        # nie-klucz = tekst dosłowny, jak dotąd
```

Każda funkcja czyta wyłącznie swoją tablicę; `log_message` pozostaje
niezmieniony (dostaje gotowy tekst i dokłada prefiks/kolor). Tablice,
wybór języka i dodawanie komunikatów: [[Fd-005-Messages]]. Plik `010`
doładowuje `005_function_messages.sh`, gdy jest sourcowany osobno (np. w
testach), i nie używa zewnętrznych poleceń — działa przy pustym `PATH`.

### `log_message LEVEL MSG...`

Bazowa implementacja. Pusty `LEVEL` albo brak wiadomości → `"NOTHING TO
LOG"` (błąd wywołania samej funkcji logującej, nie logowanej treści).
Nierozpoznany `LEVEL` dostaje generyczny prefiks (`${LEVEL^^} `) zamiast
błędu — nowe poziomy logowania nie muszą być tu jawnie dodane, żeby
działały.

**Wszystkie poziomy piszą na stdout**, nie stderr — istotne dla funkcji
zwracających dane przez `$(...)`: jeśli funkcja loguje diagnostykę i
jednocześnie zwraca wartość przez `echo`, log **zanieczyszcza** przechwycony
wynik, chyba że wołający jawnie przekieruje logi na stderr wokół takiego
wywołania. Ten problem i jego rozwiązanie (blok `{ ... } >&2`) opisany jest
wprost w komentarzach `_fido2_resolve_device` ([[Fd-150-Fido2]]) i
`_gpg_card_require` ([[Fd-155-Git-Signing]]).

### `log_error` — dodatkowo stack trace

Jedyny poziom, który poza samym komunikatem wywołuje `print_stack_trace()`
— wypisuje `FUNCNAME`/`BASH_SOURCE`/`BASH_LINENO` całego łańcucha wywołań
w momencie błędu, ułatwiając debugowanie bez ręcznego dodawania `set -x`.

### `log_exterminatus PATTERN`

Nie jest w tabeli powyżej — osobna funkcja tematyczna, nie kolejny poziom
`log_message`. Wypisuje przez `log_man` żartobliwy komunikat
("W wierności Złotemu Tronowi... ogłaszam Exterminatus na `PATTERN`")
używany przez `exterminatus`/`git_exterminatus` (patrz [[Fd-020-Process]],
[[Git-Functions]]).

## Zobacz też

- [[Fd-005-Messages]] — tablice komunikatów `MSG_*` i wybór języka.
- [[Bash-Colors]] — zmienne `$C_*` używane jako prefiksy kolorów.
- [[Fd-150-Fido2]] / [[Fd-155-Git-Signing]] — przykłady funkcji, które muszą
  jawnie przekierować logi na stderr, żeby nie zanieczyścić przechwyconego
  `$(...)`.
