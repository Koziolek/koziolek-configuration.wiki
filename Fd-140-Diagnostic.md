# `bash/functions.d/140_function_diagnostic.sh`

`hwinfo` — zrzut konfiguracji sprzętowej (CPU, płyta główna/BIOS, RAM,
GPU) — i `run_diagnostic` — most do prywatnego repo `fix-comp` z
pełniejszą diagnostyką systemu. Dwa niezależne tematy w jednym pliku.

## `hwinfo`

Wersja Linux, oparta o `dmidecode` (wymaga roota) i `lspci`/`/proc`.
macOS cieniuje `_hwinfo_check_deps`/`hwinfo_cpu`/`hwinfo_motherboard`/
`hwinfo_ram`/`hwinfo_gpu` wersją opartą o `system_profiler`/`sysctl`
(patrz [[Konteksty|Contexts]]) — orkiestrator `hwinfo()` zostaje wspólny,
ten sam wzorzec co `resize_to_full` + `detect_display_env`
([[Fd-130-Screen]]).

```bash
sudo hwinfo
```

`_hwinfo_check_deps` (prywatna) sprawdza `dmidecode`+`lspci` i `EUID == 0`
przed czymkolwiek — brak zależności albo brak roota → czytelny błąd z
podpowiedzią instalacji, zamiast częściowego/mylącego wyniku.

Cztery sekcje, każda osobną funkcją (wywoływalną też pojedynczo):

- `hwinfo_cpu` — `dmidecode -t processor` (model, gniazdo, rdzenie) +
  `/proc/cpuinfo` (aktualny takt).
- `hwinfo_motherboard` — `dmidecode -t baseboard` + `-t bios`.
- `hwinfo_ram` — `dmidecode -t memory`, parsowane `awk`-iem do listy
  **tylko zajętych slotów** (pomija `No Module Installed`/`Size: Unknown`)
  + łączny rozmiar z `/proc/meminfo`.
- `hwinfo_gpu` — `lspci` (typ karty) + `nvidia-smi` albo `rocm-smi`
  (jeśli dostępne — model, driver, VRAM, temperatura), fallback
  `dmidecode -t display`.

## `run_diagnostic`

```bash
run_diagnostic [-d] [-m] [-s] [--profile ...] [--env ...] [--list-profiles]
```

Uruchamia `$WORKSPACE_TOOLS/fix-comp/pre-analyze.sh` (prywatne repo,
klonowane przez `install_lib -p` w [[Bash-Customs]]) — **z dowolnego
katalogu roboczego**. Skrypt sam liczy swoją lokalizację przez
`${BASH_SOURCE[0]}`, nie `$PWD`, więc logi lądują w
`$WORKSPACE_TOOLS/fix-comp/logs` dokładnie tak samo, jakby uruchomić go
bezpośrednio z tamtego katalogu. Wszystkie argumenty przechodzą bez zmian
do `pre-analyze.sh`.

Brak `fix-comp` (niesklonowany albo błąd `install_lib -p`) → `log_error`
z podpowiedzią sprawdzenia `bash_customs.sh`, nie próba automatycznego
klonowania w locie.

## `hwinfo` vs `fix-comp`/`run_diagnostic` — kiedy które

`hwinfo` to **jednorazowy zrzut konfiguracji sprzętu** wprost z tego
repo, bez zależności od `fix-comp`. `run_diagnostic`/`fix-comp` to
**pełna diagnostyka stanu systemu** (logi, skrypty analityczne, raporty)
— osobny, prywatny projekt, tu tylko wpięty jako wywołanie.

## Zobacz też

- [[Konteksty|Contexts]] — cieniowanie `hwinfo_*` na macOS.
- [[Fd-130-Screen]] — `detect_display_env`, ten sam wzorzec orkiestrator +
  cień per-system.
- [[Bash-Customs]] — klonowanie `fix-comp` przez `install_lib -p`.
