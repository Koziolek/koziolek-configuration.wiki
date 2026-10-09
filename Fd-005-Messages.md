# `bash/functions.d/005_function_messages.sh` + `bash/messages/`

Komunikaty logów żyją poza kodem, w tablicach asocjacyjnych per język
(`bash/messages/messages.<LANG>.sh`), a funkcje `log_*` ([[Fd-010-Log]])
składają z nich gotowy tekst. Dzięki temu ten sam kod może mówić po polsku
albo po angielsku, a treść komunikatów można zmieniać bez dotykania logiki.

## Układ plików

- `bash/messages/messages.pl.sh` — język bazowy (zawsze ładowany).
- `bash/messages/messages.en.sh` — nakładka angielska.
- Każdy plik to wyłącznie przypisania do **pięciu tablic, po jednej na poziom
  logowania**: `MSG_DEBUG`, `MSG_INFO`, `MSG_WARN`, `MSG_ERROR`, `MSG_MAN`.
- Klucz ma postać `<obszar>.<nazwa>` (np. `install_lib.no_access`,
  `git.no_changes`), wartość to szablon dla `printf` (`%s`, `%d`, literalny
  `%` zapisujemy jako `%%`).

```bash
MSG_WARN[install_lib.no_access]="Brak dostępu do repozytorium %s — pomijam"
```

## Użycie

```bash
log_warn install_lib.no_access "$url"     # klucz + wartości placeholderów
log_info "dowolny dosłowny tekst"          # stare wywołania działają bez zmian
```

Każda `log_<poziom>` czyta **wyłącznie własną tablicę** (`log_warn` →
`MSG_WARN`). Pierwszy argument, który nie jest kluczem tej tablicy, jest
traktowany jako dosłowny tekst — dlatego migracja szła plik po pliku, a
`log_message` (który dostaje gotowy komunikat i tylko dokłada prefiks/kolor)
**nie został zmieniony**. Wartości placeholderów są danymi: `%` ani `$(…)`
w argumencie nie są interpretowane.

## Wybór języka

Kolejność: `MESSAGES_LANG` (np. w `~/.senv`) > `LC_ALL` > `LC_MESSAGES` >
`LANG` (dwuliterowy kod). `C`/`POSIX`/puste/nieznany plik → `pl`. Ładowany
jest zawsze `pl`, a wybrany język nakłada się na niego, więc klucz bez
tłumaczenia wraca po polsku.

Funkcje pliku `005`:

| Funkcja | Rola |
|---|---|
| `messages_lang` | wylicza kod języka wg powyższej kolejności |
| `messages_load` | wczytuje `pl` + nakładkę wybranego języka |
| `messages_ensure_loaded` | leniwe ładowanie — wołane przez `log_*` przy pierwszym użyciu |

Ładowanie jest **leniwe**, więc start powłoki nic nie kosztuje. W procesach
potomnych (`git fun …`, gdzie funkcje przychodzą przez `export -f`, a
tablice asocjacyjne nie są dziedziczone) loader działa dzięki eksportowanym
`MESSAGES_DEFAULT_LANG` i `_MESSAGES_DIR_DEFAULT`. Loader i guard w
`010_function_log.sh` nie używają zewnętrznych poleceń (`dirname`), więc
działają nawet przy pustym `PATH`. `MESSAGES_DIR` przekierowuje na inny
katalog (testy).

## Dodawanie komunikatu

1. Dodaj klucz do tablicy właściwego poziomu w `messages.pl.sh` **i**
   `messages.en.sh` (klucze nazywamy po angielsku: `obszar.krotki_opis`).
2. Wołaj `log_<poziom> klucz args…`.
3. Kolor wokół tekstu: przekaż wartość z kolorem jako argument
   (`"${C_BOLD}$name${C_NC}"`) albo użyj dwóch `%s` (`"\n%sTytuł:%s"`).

Dosłownie zostają linie, w których kolor, element listy albo zrzut danych
jest częścią komunikatu (`"  - $r"`, `"user.name = $name"`, separatory
`----`), polecenia do skopiowania (`git branch -M …`) oraz generyczny
`log_error "$message"`. Pliki bez loggerów (`echo` w `packages/*.sh`,
`install.sh`) nie podlegają migracji.

## Nowy język

Nowy plik `messages.<lang>.sh` z tłumaczeniami; brakujące klucze wracają po
polsku. Test `testEveryPolishKeyHasEnglishTranslation` pilnuje kompletności
`en`.

## Testy

`test/unit/test_messages.sh`, m.in.:

- każdy klucz użyty w kodzie (`log_<poziom> obszar.nazwa`) ma definicję w
  tablicy swojego poziomu w `pl` i `en`,
- liczba placeholderów jest taka sama w `pl` i `en` dla każdego klucza,
- kompletność tłumaczeń `en`, zachowanie w procesach potomnych i przy pustym
  `PATH`.

Testy asertujące polskie teksty ustawiają `MESSAGES_LANG=pl` (inaczej wynik
zależałby od `LANG` maszyny); testy mockujące `log_*` widzą „klucz argumenty”.

## Zobacz też

- [[Fd-010-Log]] — funkcje `log_*` korzystające z tych tablic.
- [[Test-Guide]] — konwencje testów.
