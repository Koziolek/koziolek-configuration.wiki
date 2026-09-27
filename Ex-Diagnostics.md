# Przykład: diagnostyka systemu — kiedy `hwinfo`/`run_diagnostic` z tego repo, a kiedy pełny `fix-comp`

Cel: wiedzieć, którego narzędzia użyć do czego — ten repo ma dwie różne
funkcje diagnostyczne o różnym zakresie (patrz [[Fd-140-Diagnostic]]).

## Szybki zrzut sprzętu — `hwinfo`

Gdy potrzeba **jednorazowego** zrzutu konfiguracji sprzętowej (CPU, płyta
główna/BIOS, RAM, GPU), np. do wklejenia w zgłoszenie albo szybkiego
sprawdzenia "co to za maszyna":

```bash
sudo hwinfo
```

Wymaga roota (czyta `dmidecode`) i pakietów `dmidecode`+`pciutils`
(patrz [[Pkg-Apt-Packages]]/[[Pkg-Yum-Packages]]). Działa **bez**
prywatnego repo `fix-comp` — samodzielna funkcja w tym repo.

Pojedyncze sekcje osobno, jeśli potrzeba tylko jednej:

```bash
hwinfo_cpu
hwinfo_gpu
```

## Pełna diagnostyka stanu systemu — `run_diagnostic`

Gdy potrzeba **głębszej** analizy (logi, skrypty analityczne, raporty) —
np. maszyna się zawiesza, coś działa wolno, podejrzenie problemu ze
sprzętem/systemem, które `hwinfo` samo nie wyjaśni:

```bash
run_diagnostic
run_diagnostic --profile szybki
run_diagnostic --list-profiles
```

`run_diagnostic` to **most** do prywatnego repo `fix-comp`
(`pre-analyze.sh`) — klonowanego jednorazowo przez `install_lib -p` w
[[Bash-Customs]]. Logi lądują w `$WORKSPACE_TOOLS/fix-comp/logs`,
niezależnie od katalogu, z którego `run_diagnostic` odpalono (skrypt sam
liczy swoją lokalizację przez `${BASH_SOURCE[0]}`, nie `$PWD`).

## Diagnostyka sieci — `netconf_diag`

Osobny, trzeci przypadek — **ciągły monitoring** zrywanych połączeń (np.
podczas telekonferencji), nie jednorazowy zrzut:

```bash
sudo netconf_diag -d 30 -t 8.8.8.8
```

Patrz [[Fd-120-Net-Diag]] — osobna funkcja, w tym repo (nie `fix-comp`),
bo skupia się wyłącznie na sieci, nie ogólnym stanie systemu.

## Podsumowanie

| Potrzeba | Funkcja | Repo |
|---|---|---|
| Szybki zrzut sprzętu | `hwinfo` | ten repo |
| Głęboka diagnostyka stanu systemu | `run_diagnostic` | `fix-comp` (przez ten repo) |
| Zrywane połączenia sieciowe w czasie | `netconf_diag` | ten repo |

## Zobacz też

- [[Fd-140-Diagnostic]] — `hwinfo`/`run_diagnostic`, pełna dokumentacja.
- [[Fd-120-Net-Diag]] — `netconf_diag`.
- [[Bash-Customs]] — klonowanie `fix-comp`.
