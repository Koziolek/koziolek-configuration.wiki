# `bash/bash_history.sh`

Konfiguracja historii powłoki bash. Krótki, samodzielny plik, bez
zależności od reszty repo.

## Ustawienia

- `HISTCONTROL=ignoreboth` — nie zapisuj duplikatów ani linii zaczynających
  się spacją (ta druga część to konwencja "wpisz spację przed komendą, żeby
  nie trafiła do historii" — przydatne np. przy wklejaniu sekretów wprost
  do terminala).
- `shopt -s histappend` — historia **dopisywana** do pliku przy zamknięciu
  sesji, nie nadpisywana — wiele równoległych terminali nie gubi nawzajem
  swojej historii.
- `HISTSIZE=10000` / `HISTFILESIZE=20000` — limit w pamięci / na dysku.
- `HISTFILE="$HOME/.bash_history"` — jawne ustawienie (zamiast polegać na
  domyślnym), z `chmod 600`, jeśli plik już istnieje — historia może
  zawierać wrażliwe dane (hasła wpisane przez pomyłkę, tokeny w
  argumentach), więc nie powinna być czytelna dla innych userów.

## Zobacz też

- [[Nexus-Key-Setup]] — przykład *dlaczego* w tym repo tak dba się o to,
  żeby sekrety nie trafiały do `argv`/historii (ten sam motyw, inny kontekst).
