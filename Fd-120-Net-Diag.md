# `bash/functions.d/120_net_diag.sh`

`netconf_diag` — diagnostyka **zrywanych połączeń sieciowych** w czasie
(np. podczas telekonferencji), nie jednorazowy zrzut stanu. Wersja Linux
(`ip`/`iw`/`nmcli`/`journalctl`); macOS odmawia w `contexts/darwin.sh`
(patrz [[Konteksty|Contexts]]).

## Użycie

```bash
sudo netconf_diag                    # domyślnie 15 min, cel 1.1.1.1
sudo netconf_diag -d 30 -t 8.8.8.8   # 30 minut, inny host testowy
sudo netconf_diag -i wlp2s0          # wymuszenie interfejsu
```

Wymaga uruchomienia jako root (czyta logi jądra/NetworkManager i info o
Wi-Fi) — sama funkcja i tak woła `make_me_sudo` wewnętrznie, ale jawnie
sprawdza `$EUID -ne 0` i odmawia z komunikatem, jeśli operacja finalnie
nie jest rootem.

## Co robi

1. Wykrywa interfejs (jeśli nie podano `-i`) przez `ip route get <target>`,
   fallback na trasę domyślną.
2. Zrzuca jednorazowy `sysinfo.txt` (adresacja, trasy, `resolv.conf`,
   `nmcli`/`iw`, jeśli dostępne).
3. Startuje **w tle**: `mtr` (ciągły traceroute w kawałkach po 20 próbek)
   i — jeśli interfejs jest bezprzewodowy — telemetrię Wi-Fi (`iw dev
   link` co 2s).
4. **Monitor pingu w pętli** (co `INTERVAL`=1s) do bramy i do celu.
   **Zdarzenie** (`connectivity_drop`/`_restored`) loguje się dopiero po
   **dwóch kolejnych** nieudanych pingach, nie po pierwszym — pojedynczy
   zgubiony pakiet to szum, nie realny problem.
5. Przy każdym zdarzeniu (start/koniec/drop/restore) — pełny `snapshot()`:
   stan interfejsu, trasy, aktywne połączenia (`ss -tpna`), ostatnie 200
   linii `journalctl` z NetworkManager i jądra.
6. Na koniec: zabija procesy w tle (`mtr`/Wi-Fi telemetry), pakuje cały
   katalog wyjściowy do `.tar.gz`.

Katalog wyjściowy domyślnie `/tmp/netconf-<timestamp>` (override `-o`).
Najważniejsze pliki: `monitor.log` (ciągły log pingów), `events.log`
(snapshoty przy zdarzeniach), `mtr_<target>.txt`, `wifi.log`.

## Zobacz też

- [[Konteksty|Contexts]] — cieniowanie na macOS (`ip`/`iw`/`nmcli`/
  `journalctl` niedostępne).
- [[Fd-020-Process]] — `make_me_sudo`/`unmake_me_sudo`.
