# `packages/ubuntu/update.sh`

Raport stanu + aktualizacja dla Ubuntu/Debian/WSL — **dwie fazy**, obie
widoczne w bloku `Main` na końcu pliku.

## Faza 1 — raport stanu (`check_*`)

```bash
check_apt_packages   # dpkg-query per pakiet z all_apt_packages -> ✓/✗
check_gh
check_docker
check_kubectl
check_asdf
check_difft
check_sdkman
check_apps
```

Każda `check_*` tylko **wypisuje** stan (`ok`/`missing`/`warn`, kolorowane
helpery zdefiniowane na górze pliku) — żadna nic nie instaluje. Wynik
zbierany do tablic (`APT_MISSING`, `APT_INSTALLED`, `PACKAGES_UNAVAILABLE`).

## Faza 2 — aktualizacja (`update_*`)

```bash
refresh_apt_gpg_keys   # z commons/gpg_fix.sh — patrz Pkg-Gpg-Fix
repair_broken_dkms_packages   # wrapper fixa dkms — patrz Pkg-Dkms-Fix
update_apt_packages
repair_broken_dkms_packages   # ponownie, po upgrade
update_gh
update_docker
update_kubectl
update_asdf             # ten sam algorytm co bash/functions.d/030.../update_asdf
update_difft             # reinstall: cargo install --locked difftastic
update_sdkman             # sdk upgrade java/maven/mvnd
update_claude             # claude update (brak claude = tylko ostrzeżenie)
update_calibre            # ponowne uruchomienie instalatora (instaluje, gdy brak)
update_git_bug            # Pkg-Git-Bug (instaluje, gdy brak)
```

Klucze GPG naprawiane **przed** `update_apt_packages` — błędy `NO_PUBKEY`
zablokowałyby `apt-get upgrade` na tych samych repozytoriach, które
`refresh_apt_gpg_keys` właśnie naprawia (patrz [[Pkg-Gpg-Fix]]).

Na końcu: podsumowanie pakietów niedostępnych w repozytoriach
(`PACKAGES_UNAVAILABLE`) i martwych repozytoriów (`REPOS_DEAD`,
wypełniane przez `refresh_apt_gpg_keys`) — obie listy wymagają **ręcznej**
interwencji, skrypt ich nie naprawia automatycznie.

## Claude Code

`update_claude` (ostatni krok fazy 2, po SDKMAN): `claude update`. Brak `claude` →
tylko ostrzeżenie (instalacja należy do `*/install.sh`), błąd
aktualizacji → ostrzeżenie, nie przerywa skryptu.

## Zobacz też

- [[Pkg-Gpg-Fix]] — `refresh_apt_gpg_keys`, wspólna z [[Pkg-Update-Vanilla]].
- [[Pkg-Dkms-Fix]] — naprawa pakietów `*-dkms`, [[Pkg-Fixes-Runner]] — rejestr napraw.
- [[Pkg-Git-Bug]] — `update_git_bug`.
- [[Pkg-Apt-Packages]] — lista pakietów.
- [[Pkg-Initial-Ubuntu]] — instalacja początkowa (ten plik to jej odpowiednik do aktualizacji).
