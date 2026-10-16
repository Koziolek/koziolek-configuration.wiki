# `update_packages.sh`

Dispatcher analogiczny do [[Initial-Packages-Sh]], tylko dla
`packages/<system>/update.sh` zamiast `packages/<system>/install.sh`:

```bash
./update_packages.sh
```

Identyczny mechanizm: lokalny `bash/contexts/detect.sh`
([[Konteksty]]), `resolve_vanilla_subsystem` (guard immutable
host Vanilla), `context_package_suffix` (mapowanie kontekst → sufiks
skryptu), `exec bash target`, zmienna `PACKAGES_DISPATCH_DRY_RUN`.

## Zobacz też

- [[Initial-Packages-Sh]] — bliźniaczy dispatcher, instalacja zamiast aktualizacji.
- [[Install-Sh]] — bootstrap dla świeżej maszyny (klon + `initial_packages.sh`).
- [[Konteksty]] — źródło prawdy mapowania kontekst → sufiks.
