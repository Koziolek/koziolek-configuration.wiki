# Przykład: zadania cron

Opis funkcji: [[Fd-160-Cron]].

## Backup co noc, log w `~/.cache/cron/`

```bash
cron_add "codziennie o 03:00" "$HOME/bin/backup.sh --full"
# Dodano wpis: 0 3 * * * /home/ja/bin/backup.sh --full >> /home/ja/.cache/cron/backup.sh.log 2>&1
tail -f ~/.cache/cron/backup.sh.log
```

Powtórzenie tego samego polecenia nic nie zmienia (`Wpis już istnieje`).

## Własna nazwa logu, bez logu

```bash
cron_add -n sync-notatek "co 15 min" "rsync -a ~/notes/ nas:/notes/"
cron_add --no-log "w poniedziałek o 08:00" "notify-send 'Standup'"
```

## Sprawdzenie harmonogramu bez dopisywania

```bash
cron_schedule "co 2 godziny"       # 0 */2 * * *
cron_schedule "kiedyś tam"; echo $?  # 1
```

## Lista (własne + cudze, tylko do odczytu) i usuwanie

```bash
cron_list          # Twój crontab z numerami + /etc/crontab, /etc/cron.d, inni użytkownicy
cron_list -o       # tylko własne
cron_remove 2      # po numerze z listy
cron_remove backup # po wzorcu (gdy pasuje kilka wpisów — błąd, podaj numer)
```

Zadania innych użytkowników i systemu są widoczne, ale `cron_remove` i
pozostałe funkcje ich nie ruszą.

## Edycja ręczna z walidacją

```bash
VISUAL="code -w" cron_edit   # błędna linia → numer linii i pytanie o ponowną edycję
```
