# `initial_packages.sh`

Dispatcher dla repo **już sklonowanego** — to on wybiera skrypt systemu
(woła go też [[Install-Sh]] po klonie), bez sieci:

```bash
./initial_packages.sh
```

Sourcuje lokalny `bash/contexts/detect.sh` bezpośrednio (patrz
[[Konteksty]]) i woła wprost `context_package_suffix()` +
`resolve_vanilla_subsystem()` — **jedyne źródło prawdy** tego mapowania.
To **jedyne** miejsce z tym mapowaniem — [[Install-Sh]] tylko klonuje repo i
woła ten dispatcher.

```bash
target="$SCRIPT_DIR/packages/${suffix}/install.sh"
exec bash "$target" "$@"
```

`exec` na końcu — podmienia proces dispatchera na docelowy skrypt
instalacyjny, nie tylko go woła.

Zmienna `PACKAGES_DISPATCH_DRY_RUN` — wypisz wybrany skrypt i wyjdź (testy:
`test/unit/test_packages_dispatch.sh`).

## Zobacz też

- [[Install-Sh]] — bootstrap dla świeżej maszyny: klonuje repo i woła ten dispatcher.
- [[Update-Packages-Sh]] — ten sam wzorzec, dla aktualizacji zamiast instalacji.
- [[Konteksty]] — `context_package_suffix`/`resolve_vanilla_subsystem`.
