# `packages/commons/fixes.d/010_dkms.sh`

Naprawa pakietów `*-dkms` w stanie half-configured (np. `v4l2loopback-dkms`):

```
Error! DKMS tree already contains: v4l2loopback-0.12.7
You cannot add the same module/version combo more than once.
```

`postinst` robi `dkms add`, a w drzewie DKMS został wpis po poprzedniej
wersji (`prerm` nie zdążył go sprzątnąć). Pakiet zostaje w stanie `iF`, a
każdy kolejny `apt` wypisuje ten sam błąd — nie blokuje, ale daje
false-positive w monitoringu.

## Fix `dkms` (rejestr [[Pkg-Fixes-Runner]])

`FIX_ID=dkms`, `FIX_PHASE="pre-apt post-apt"`, `FIX_CONTEXTS=debian` (ubuntu,
vanilla, wsl), `FIX_NEEDS_ROOT=1`, `FIX_RISK=low`.

- **`fix_detect`** — tylko odczyt. Brak `dkms` → `na`. Uszkodzone są pakiety
  `*-dkms` z pożądanym stanem `i` i statusem `F/H/U/W/T` w `dpkg-query`
  (dodatni dowód). Stany `rc`/`un` (usunięte) **nie** są uszkodzeniem i nie są
  ruszane. Szczegół raportu: lista pakietów.
- **`fix_apply`** — dla każdego takiego pakietu: `dkms remove <moduł>/<wersja>
  --all` dla katalogów `/usr/src/<moduł>-<wersja>` z `dpkg -L`, potem `dpkg
  --configure <pkg>` — **nie** apt, bo apt przy każdym wywołaniu sam domyka
  niedokończone pakiety i trafiałby w ten sam błąd. Nieudany `--configure` →
  `failed` z poleceniem do ręcznego uruchomienia.
- **`fix_verify`** — nic nie zostało w stanie `iF`.

## Wołanie

Wrapper `repair_broken_dkms_packages` (`dkms_fix.sh`) został usunięty (#144,
krok 6). `ubuntu/update.sh` i `vanilla/update.sh` wołają
`apply_fixes pre-apt` i `apply_fixes post-apt` ([[Pkg-Fixes-Apply]]) —
dwukrotne wywołanie wynika z `FIX_PHASE="pre-apt post-apt"` fixa, nie z
ręcznego duplikatu w skrypcie. Prefiks roota bierze z `$SUDO` skryptu
(`FIXES_SUDO`), więc `update_*` może zapytać o hasło zamiast `sudo -n`.
Do monitoringu: `--check` bez roota ([[Pkg-Fixes-Check]]).

## Testy

`test/unit/test_dkms_fix.sh` — mocki `dpkg-query`/`dpkg`/`dkms` w
ograniczonym `PATH` (fix leci w osobnym procesie): zdrowy system, brak
`dkms`, `rc`/`un`, `--check` niczego nie dotyka, kolejność remove → configure,
nieudany configure, idempotencja, obie fazy przez `apply_fixes` (kod 0, prefiks `$SUDO`).

## Zobacz też

- [[Pkg-Fixes-Runner]] — kontrakt rejestru i runner.
- [[Pkg-Fixes-Apply]] — wołanie ze skryptów.
- [[Pkg-Update-Ubuntu]] / [[Pkg-Update-Vanilla]] — konsumenci.
