# `bash/functions.d/020_function_process.sh`

Zarządzanie procesami, portami i uprawnieniami root. Dostarcza
`make_me_sudo`/`unmake_me_sudo` — parę funkcji, na której opiera się
większość innych modułów w repo wymagających roota (moduły `services/`,
`155_function_gpg_card.sh`, `156_.../157_...`, i inne).

## Funkcje

### `make_me_sudo` / `unmake_me_sudo`

```bash
make_me_sudo
$SUDO cp coś /gdzieś
unmake_me_sudo
```

`make_me_sudo` ustawia `$SUDO='sudo'` (albo pusty string, jeśli już `EUID
== 0`) i `$RESET_SUDO`. `unmake_me_sudo` cofa oba — jeśli `RESET_SUDO`
było ustawione, dodatkowo robi `$SUDO -K` (kasuje cache tokenu sudo, żeby
uprawnienia root nie zostały "otwarte" dłużej niż potrzeba tej jednej
operacji). Wzorzec `${SUDO:-}` (nie goły `sudo`) używany jest konsekwentnie
w całym repo — funkcja działa identycznie, czy powłoka jest rootem, czy
nie.

### `exterminatus PATTERN` / `--sudo`

Zabija (`kill -9`) wszystkie procesy pasujące do `PATTERN` (`pgrep -f`).
Przed zabiciem wypisuje trafione procesy (`pgrep -af`) przez `log_info` —
widoczność **przed** nieodwracalną operacją. `--sudo` jako pierwszy
argument owija operację w `make_me_sudo`/`unmake_me_sudo`. Alias
`order66`/`omega-protocol` (patrz [[Bash-Aliases]]); `git_exterminatus`
(patrz [[Git-Functions]]) to zupełnie inna funkcja mimo podobnej nazwy —
kasuje zmergowane gałęzie git, nie procesy systemowe.

### `_listening_socket_pairs` (prywatna)

Wersja Linux (`ss -tulpn`), parsowana przez `awk` do par `PID:PORT`, jeden
wpis na linię. macOS cieniuje tę funkcję w `bash/contexts/darwin.sh`
(`lsof` zamiast `ss` — patrz [[Konteksty|Contexts]]). Wymaga, żeby
wołający wcześniej ustawił `$SUDO` (sama nie woła `make_me_sudo`).

### `who_use_port [--sudo] PORT`

Woła `_listening_socket_pairs`, potem dzieli wyniki na **dokładne**
trafienia (`pport == PORT`) i **częściowe** (`PORT` jako podciąg) —
dokładne wypisywane pierwsze. Zamienia dawne podejście "grep PORT na
całej linii `ss`" (które łapało przypadkowe trafienia w PID-zie czy nazwie
procesu, nie tylko w numerze portu) na strukturalne parsowanie par.

### `reswap`

`swapoff -a` + `swapon -a` — czyści pamięć swap. Wersja Linux; macOS
odmawia (`log_warn` + `return 1`) w `contexts/darwin.sh`, bo `swapoff`/
`swapon` nie istnieją.

### `who_use_swap`

Iteruje `/proc/[0-9]*/status`, wyciąga `VmSwap` i `Name` dla procesów z
niezerowym swapem, sortuje malejąco, pokazuje top 10 (`head`).

## Zobacz też

- [[Konteksty|Contexts]] — `_listening_socket_pairs`/`reswap`/`who_use_swap`
  cieniowane na macOS.
- [[Bash-Aliases]] — `order66`/`omega-protocol` (`exterminatus`).
- [[Git-Functions]] — `git_exterminatus` (inna funkcja, podobna nazwa).
