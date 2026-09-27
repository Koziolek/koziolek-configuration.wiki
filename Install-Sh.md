# `install.sh`

Jednoplikowy bootstrap — punkt wejścia dla **świeżej maszyny bez klonu**:

```bash
curl -fsSL https://raw.githubusercontent.com/Koziolek/koziolek-configuration/master/install.sh | bash
```

## Co robi (7 kroków, ponumerowane w kodzie)

1. `ensure_git` — instaluje `git`, jeśli brak (macOS: podpowiada `xcode-select
   --install` i przerywa — Command Line Tools trzeba zainstalować ręcznie
   przed ponowieniem).
2. `detect_ctx` — pobiera `bash/contexts/detect.sh` z GitHuba (albo, w
   testach, `$CONFIG_CONTEXT_FORCE` bez sieci) i woła `detect_context`.
3. `resolve_vanilla` — rozróżnia immutable **host** Vanilla OS od
   subsystemu `apx` (patrz [[Pkg-Initial-Vanilla]]). Kod `2` = host →
   przerwij z instrukcją `vso shell`.
4. `select_script` — mapuje kontekst na `initial_packages_<system>.sh`.
5. Klon repo — sourcuje `packages/prepare_workspace.sh`
   ([[Pkg-Prepare-Workspace]]) z GitHuba, woła `prepare_workspace`.
6. Uruchamia lokalny (już sklonowany) `packages/initial_packages_<system>.sh`.
7. Komunikat końcowy.

## Musi działać w 100% offline pod testami

Leci przez potok (`curl | bash`) — **nie może** zależeć od
`${BASH_SOURCE[0]}` jako ścieżki do pliku (nie istnieje w tym trybie).
`resolve_vanilla`/`select_script` to **celowo zduplikowane** kopie
`resolve_vanilla_subsystem`/`context_package_suffix` z
`bash/contexts/detect.sh` (patrz [[Konteksty|Contexts]]) — nie fetchowane
stamtąd, bo `detect_ctx()` z `$CONFIG_CONTEXT_FORCE` ustawionym (testy)
musi działać **bez żadnego zapytania sieciowego**, a dalszy fetch samej
logiki mapowania byłby na tej ścieżce zbędnym narzutem.

Zmienne: `KOZIOLEK_REF` (gałąź źródłowa, domyślnie `master`),
`INSTALL_DISPATCH_DRY_RUN` (wypisz wybrany skrypt i wyjdź — testy),
`CONTAINERENV_FILE`/`HOST_OS_RELEASE_FILE` (pośrednictwo ścieżek plików
dla testów, zamiast prawdziwych `/run/.containerenv`/`/run/host/etc/os-release`).

## Zobacz też

- [[Initial-Packages-Sh]] — ten sam dispatch, ale dla repo już sklonowanego
  (bez sieci, bez duplikacji logiki).
- [[Pkg-Prepare-Workspace]] — klon repo (krok 5).
- [[Konteksty|Contexts]] — `resolve_vanilla_subsystem`/`context_package_suffix`,
  źródło prawdy dla zduplikowanej tu logiki.
