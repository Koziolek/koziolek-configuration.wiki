# `update_packages.sh`

Dispatcher analogiczny do [[Initial-Packages-Sh]], tylko dla
`packages/update_packages_<system>.sh` zamiast `initial_packages_`:

```bash
./update_packages.sh
```

Identyczny mechanizm: lokalny `bash/contexts/detect.sh`
([[Konteksty|Contexts]]), `resolve_vanilla_subsystem` (guard immutable
host Vanilla), `context_package_suffix` (mapowanie kontekst → sufiks
skryptu), `exec bash target`, zmienna `PACKAGES_DISPATCH_DRY_RUN`.

## Zobacz też

- [[Initial-Packages-Sh]] — bliźniaczy dispatcher, instalacja zamiast aktualizacji.
- [[Install-Sh]] — wariant dla świeżej maszyny bez klonu.
- [[Konteksty|Contexts]] — źródło prawdy mapowania kontekst → sufiks.
