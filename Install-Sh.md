# `install.sh`

Jednoplikowy bootstrap — punkt wejścia dla **świeżej maszyny bez klonu**:

```bash
curl -fsSL https://raw.githubusercontent.com/Koziolek/koziolek-configuration/master/install.sh | bash
```

## Co robi (i nic więcej)

1. `ensure_git` — instaluje `git`, jeśli brak (macOS: podpowiada `xcode-select
   --install` i przerywa — Command Line Tools trzeba zainstalować ręcznie
   przed ponowieniem).
2. `clone_repo` — klonuje repo do `~/workspace/koziolek-configuration` i
   podpina symlink `~/.koziolek-configuration` (idempotentnie, bez `pull` —
   istniejący klon zostaje nietknięty).
3. `bash ~/.koziolek-configuration/initial_packages.sh` — dalej działa
   dispatcher z klona ([[Initial-Packages-Sh]]).

Niczego poza `git clone` nie pobiera z sieci i **nie ma własnej logiki wyboru
systemu**: wykrycie kontekstu, rozróżnienie host/subsystem Vanilli i
mapowanie na `packages/<system>/install.sh` robi dispatcher z klona
(`context_package_suffix` / `resolve_vanilla_subsystem`, patrz [[Konteksty]]).
Jedno miejsce, bez zduplikowanych kopii — wcześniejsza wersja trzymała kopię
mapowania w `install.sh`, żeby działać offline przed klonem.

Leci przez potok (`curl | bash`), więc nie zależy od `${BASH_SOURCE[0]}`
jako ścieżki do pliku.

## Zmienne

- `KOZIOLEK_REF` — gałąź/tag do sklonowania (`git clone --branch`); dotyczy
  tylko świeżego klona.
- `PROJECT_CLONE_URL` — adres klona (domyślnie HTTPS GitHub); testy
  podstawiają lokalne repo.

## Testy

`test/unit/test_install_dispatch.sh` — offline: lokalne repo w `mktemp`,
podmieniony `HOME`. Pilnuje też, że `install.sh` nie zawiera
`raw.githubusercontent`, `curl -`, `wget` ani `detect_context` poza
komentarzami.

## Zobacz też

- [[Initial-Packages-Sh]] — dispatcher, który `install.sh` uruchamia po klonie.
- [[Pkg-Prepare-Workspace]] — klon repo dla `packages/*/install.sh` (tu klon jest inline).
- [[Konteksty]] — `resolve_vanilla_subsystem`/`context_package_suffix`.
