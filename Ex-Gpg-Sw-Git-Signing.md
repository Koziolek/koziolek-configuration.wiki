# Przykład: podpisywanie commitów softwarowym kluczem GPG

Cel: `git commit`/`git tag` podpisane kluczem PGP, który leży w zwykłym
keyringu `~/.gnupg` (nie na karcie/FIDO2). Dla sprzętu bez apletu OpenPGP
i bez FIDO2 — albo gdy po prostu nie chcesz klucza sprzętowego.

> Masz kartę z apletem OpenPGP? [[Ex-Gpg-Card-Signing]] jest bezpieczniejszy
> — klucz nigdy nie opuszcza karty. Masz FIDO2 bez OpenPGP?
> [[Ex-Ssh-Sk-Signing]] też jest sprzętowy. Ten przykład jest na sytuację,
> gdy żadne z powyższych się nie da.

## 1. Miej klucz w keyringu

```bash
gpg_sw_generate "Jan Kowalski" "jan@example.com"
```

Pełny opis tego kroku (passphrase, zmienne, eksport na keyserver) —
[[Ex-Gpg-Sw-Key-Create]]. Jeśli już masz klucz z tamtego przykładu (albo z
[[Ex-Gpg-Sw-Signing]], bo używasz go też do Mavena), pomiń ten krok.

## 2. Skonfiguruj git na tej maszynie

```bash
gpg_sw_git_setup
```

Bez argumentu bierze `keyid` z ostatniego `gpg_sw_generate`
(`~/.config/git-configuration-signing/gpg-sw.cfg`). Z jawnym keyid:

```bash
gpg_sw_git_setup DEADBEEF...
```

Ustawia `user.signingkey`/`gpg.format openpgp`/`commit.gpgsign`/
`tag.gpgSign` w **stubie** `~/.gitconfig` (patrz [[Git-Config-Template]])
— bez wymogu karty, w przeciwieństwie do `gpg_git_setup`.

## 3. Sprawdź, że działa

```bash
gpg_sw_test
```

Próbny `--clearsign` — poprosi o passphrase (raz na sesję `gpg-agent`).
Nic nie zapisuje.

## 4. Commituj normalnie

```bash
git commit -m "feat: coś"
# -> passphrase (raz na sesję agenta), jeśli klucz go wymaga
git log --show-signature -1
```

## Każda kolejna maszyna

Softwarowy klucz **nie przenosi się sam** — albo wyeksportuj/zaimportuj go
ręcznie (patrz [[Ex-Gpg-Sw-Key-Create]]#Kopiowanie-klucza-na-inną-maszynę),
albo wygeneruj osobny klucz na każdej maszynie i uruchom `gpg_sw_git_setup`
z jego keyid.

## Wyłączenie na tej maszynie

```bash
gpg_sw_git_disable
```

## Uwaga: wyklucza się z pozostałych metod

`gpg_sw_git_setup`, `gpg_git_setup` ([[Ex-Gpg-Card-Signing]]) i
`ssh_sk_git_setup` ([[Ex-Ssh-Sk-Signing]]) **wzajemnie się nadpisują**
(`gpg.format`/`user.signingkey`) — na maszynie aktywna jest jedna metoda,
ta ostatnio skonfigurowana.

## Zobacz też

- [[Fd-155-Git-Signing]] — pełna dokumentacja sekcji GPG software.
- [[Ex-Gpg-Sw-Key-Create]] — generowanie/eksport samego klucza.
- [[Ex-Gpg-Sw-Signing]] — ten sam klucz do podpisu **artefaktów Mavena**
  (Maven Central) zamiast/obok commitów.
- [[Ex-Gpg-Card-Signing]] / [[Ex-Ssh-Sk-Signing]] — alternatywy sprzętowe.
