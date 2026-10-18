# Pkg-Calibre-Deps

`packages/commons/calibre_deps.sh` — funkcja `calibre_install_deps`, wołana przez
`install_calibre` i `update_calibre` w `{ubuntu,vanilla,redhat}/{install,update}.sh`
**przed** oficjalnym instalatorem calibre. Sourcowana (`$COMMONS_DIR/calibre_deps.sh`), nie wykonywana.

## Po co

Binarka calibre ładuje wtyczkę Qt `xcb`, której brakuje biblioteki `libxcb-cursor`
(`Could not load the Qt platform plugin "xcb"`). Na Vanilla OS (subsystem `apx`) i w minimalnych
instalacjach pakietu nie ma w standardzie.

## Działanie

| Menedżer | Pakiet |
|---|---|
| `apt-get` (Ubuntu/Debian/Vanilla) | `libxcb-cursor0` |
| `yum` (RedHat/CentOS/Fedora) | `xcb-util-cursor` |

- apt ma pierwszeństwo, gdy są oba menedżery; brak obu = no-op.
- Prefiks roota z `$SUDO` skryptu wołającego.
- Nieinteraktywne, zawsze `return 0`: błąd instalacji to ostrzeżenie (calibre i tak się
  zainstaluje, tylko GUI może nie wystartować).
- W `install_calibre` wołane dopiero po sprawdzeniu `command -v calibre`, więc zainstalowany
  calibre nie wywołuje apt.
- macOS bez zmian (cask `calibre`).
- Pakiet `xcb-cursor` nie istnieje w apt — na Debianie/Ubuntu wystarczy `libxcb-cursor0`.

## Test

`test/unit/test_calibre_deps.sh` — mocki `apt-get`/`yum`/`sudo` w restrykcyjnym `PATH`
(apt, yum, pierwszeństwo apt, błąd → ostrzeżenie i kod 0, brak menedżera, prefiks `$SUDO`).

## Zobacz też

- [[Pkg-Initial-Ubuntu]], [[Pkg-Initial-Vanilla]], [[Pkg-Initial-Redhat]]
- [[Pkg-Update-Ubuntu]], [[Pkg-Update-Vanilla]], [[Pkg-Update-Redhat]]
