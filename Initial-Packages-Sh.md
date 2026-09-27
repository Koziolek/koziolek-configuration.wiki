# `initial_packages.sh`

Dispatcher dla repo **już sklonowanego** — ten sam wybór skryptu co
[[Install-Sh]], ale bez sieci, bez klonowania:

```bash
./initial_packages.sh
```

Sourcuje lokalny `bash/contexts/detect.sh` bezpośrednio (patrz
[[Konteksty|Contexts]]) i woła wprost `context_package_suffix()` +
`resolve_vanilla_subsystem()` — **jedyne źródło prawdy** tego mapowania.
W przeciwieństwie do [[Install-Sh]] **nie ma powodu do duplikacji** logiki:
lokalne sourcowanie już sklonowanego repo nic nie kosztuje (nie wymaga
sieci), więc nie ma tu tego samego kompromisu offline-testów co w
`install.sh`.

```bash
target="$SCRIPT_DIR/packages/initial_packages_${suffix}.sh"
exec bash "$target" "$@"
```

`exec` na końcu — podmienia proces dispatchera na docelowy skrypt
instalacyjny, nie tylko go woła.

Zmienna `PACKAGES_DISPATCH_DRY_RUN` — analog `INSTALL_DISPATCH_DRY_RUN` z
[[Install-Sh]] (wypisz wybrany skrypt i wyjdź, dla testów).

## Zobacz też

- [[Install-Sh]] — analogiczny dispatcher dla świeżej maszyny (bez klonu, przez sieć).
- [[Update-Packages-Sh]] — ten sam wzorzec, dla aktualizacji zamiast instalacji.
- [[Konteksty|Contexts]] — `context_package_suffix`/`resolve_vanilla_subsystem`.
