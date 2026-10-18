# `packages/redhat/update.sh`

Raport stanu + aktualizacja dla rodziny RedHat — mirror
[[Pkg-Update-Ubuntu]] (`yum` zamiast `apt`), z tą samą dwufazową strukturą
`check_*`/`update_*` (`check_yum_packages`, `check_gh`, `check_docker`,
`check_kubectl`, `check_asdf`, `check_difft`, `check_sdkman` → odpowiednie
`update_*`, na końcu dodatkowo `update_claude`, `update_calibre`, `update_git_bug` —
bez kroku `check_*`). `update_calibre` woła najpierw `calibre_install_deps` ([[Pkg-Calibre-Deps]]).

**Sekcja "Klucze GPG" pominięta** (brak odpowiednika
fix `apt-gpg`, [[Pkg-Gpg-Fix]]) — model podpisywania pakietów
`rpm`/`yum` różni się od `apt` na tyle, że ta sama logika naprawy nie ma
zastosowania; nagłówek pliku wprost to zaznacza jako świadome pominięcie,
nie przeoczenie.

## Claude Code

`update_claude` (na końcu, po SDKMAN): `claude update`. Brak `claude` →
tylko ostrzeżenie (instalacja należy do `*/install.sh`), błąd
aktualizacji → ostrzeżenie, nie przerywa skryptu.

## Zobacz też

- [[Pkg-Yum-Packages]] — lista pakietów.
- [[Pkg-Initial-Redhat]] — instalacja początkowa.
- [[Pkg-Update-Ubuntu]] — wersja referencyjna, ten sam wzorzec dwufazowy.
