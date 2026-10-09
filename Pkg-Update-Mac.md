# `packages/update_packages_mac.sh`

Raport stanu + aktualizacja dla macOS — ta sama dwufazowa struktura co
[[Pkg-Update-Ubuntu]] (`check_*` → raport, potem `update_*`), ale przez
Homebrew.

```bash
check_brew_packages / check_gh / check_docker / check_asdf / check_difft / check_sdkman
refresh_brew_state          # brew update, jednorazowo przed fazą aktualizacji
update_brew_packages / update_gh / update_docker / update_asdf / update_difft / update_sdkman / update_claude
```

Różnice względem [[Pkg-Update-Ubuntu]]: brak `check_kubectl`/
`update_kubectl` (macOS nie ma go w tym repo — patrz [[Pkg-Initial-Mac]]),
brak sekcji kluczy GPG (`refresh_apt_gpg_keys`/[[Pkg-Gpg-Fix]] dotyczy
tylko apt) — zamiast tego `refresh_brew_state` (`brew update`) jako
jednorazowy krok przed właściwymi `update_*`.

## Claude Code

`update_claude` (na końcu, po SDKMAN): `claude update`. Brak `claude` →
tylko ostrzeżenie (instalacja należy do `initial_packages_*.sh`), błąd
aktualizacji → ostrzeżenie, nie przerywa skryptu.

## Zobacz też

- [[Pkg-Brew-Packages]] — lista pakietów.
- [[Pkg-Initial-Mac]] — instalacja początkowa.
- [[Pkg-Update-Ubuntu]] — wersja referencyjna dla Linuksa, ten sam wzorzec dwufazowy.
