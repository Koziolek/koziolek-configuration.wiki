# `bash/bash_misc.sh`

Drobne, niepowiązane ze sobą ustawienia powłoki, które nie zasłużyły na
własny plik.

## Zawartość

- `shopt -s checkwinsize` — bash sprawdza rozmiar okna terminala po każdej
  komendzie i aktualizuje `$LINES`/`$COLUMNS` — bez tego programy pełnoekranowe
  po zmianie rozmiaru okna terminala mogłyby dostać nieaktualne wymiary.
- `shopt -s globstar` — **zakomentowane** (`#shopt -s globstar`), czyli
  wzorzec `**` do rekurencyjnego dopasowania katalogów jest świadomie
  wyłączony, nie zapomniany.
- `fuck()` — lazy-loading aliasu `thefuck` (poprawianie literówek w
  poprzedniej komendzie): funkcja sama się odinstalowuje (`unset -f fuck`)
  i dopiero przy pierwszym wywołaniu ładuje właściwy alias przez `eval
  "$(thefuck --alias)"`, tylko jeśli `thefuck` jest w ogóle zainstalowane.
  Ten sam wzorzec lazy-load co w [[Bash-Completion]] (`complete -D`,
  `_git_lazy`) — koszt inicjalizacji przesunięty na pierwsze realne użycie.

Komentarz w pliku wskazuje, że `lesspipe` (dla `less` na plikach
nie-tekstowych) **przeniesiono** stąd do `bash/contexts/linux.sh` — patrz
[[Konteksty|Contexts]] (nie każdy system go potrzebuje/obsługuje tak samo).

## Zobacz też

- [[Konteksty|Contexts]] — `lesspipe`, dokąd faktycznie trafiło.
- [[Bash-Completion]] — ten sam wzorzec lazy-loadingu funkcji.
