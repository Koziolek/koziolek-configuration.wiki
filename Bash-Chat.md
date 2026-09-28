# `bash/bash_chat.sh`

Jedna funkcja: `dżepetto` — klient CLI do ChatGPT (OpenAI Chat Completions
API) wprost z powłoki.

## `dżepetto`

```bash
dżepetto -p "Twój prompt" [-m model] [-t temperatura] [-k max_tokens]
dżepetto -M   # lista dostępnych modeli
dżepetto -h   # pomoc
```

Domyślne wartości: model `gpt-4o`, temperatura `0.7`, `max_tokens=1000`
(stałe `DEFAULT_*` na górze pliku). Klucz API z `$OPENAI_KEY`
(`.senv.template` w repo dokumentuje tę zmienną — patrz [[Bash-Exports]],
sekcja sekrety).

Wewnętrzna struktura: cztery zagnieżdżone funkcje lokalne wewnątrz
`dżepetto` (`models`, `ask`, `precheck`, `usage`) — nie eksportowane,
istnieją tylko w czasie wykonania `dżepetto`. Zapytania budowane przez
`jq -n` (bezpieczne escapowanie JSON, nie ręczne sklejanie stringów),
odpowiedzi parsowane też przez `jq` — błąd API (`.error.message`) i brak
treści (`.choices[0].message.content`) obsłużone jawnie, nie tylko kod
wyjścia `curl`.

**Wymaga `jq`** (nie sprawdzane jawnie przez `command -v` — brak `jq`
objawi się błędem samego wywołania `jq`, nie czytelnym komunikatem "brak
zależności" jak w nowszych modułach, np. `functions.d/150_function_fido2.sh`).

## Zobacz też

- [[Bash-Exports]] — sekcja sekretów (`~/.senv`, skąd `$OPENAI_KEY`).
