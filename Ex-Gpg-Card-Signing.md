# Przykład: podpisywanie commitów kluczem GPG z karty OpenPGP

Cel: `git commit`/`git tag` podpisane kluczem, który **nigdy nie opuszcza**
karty sprzętowej (YubiKey 5, Nitrokey 3/Pro, Token2, Thetis Pro...).

> Wymaga apletu **OpenPGP card** na kluczu. Klucze czysto FIDO2 (Thetis
> BioFP bez OpenPGP) — patrz [[Ex-Ssh-Sk-Signing]] zamiast tego przykładu.
> Klucz na karcie musi już mieć wygenerowaną/wgraną parę (`gpg --edit-key
> ... keytocard`) — provisioning karty jest poza scope tego repo.

## 1. Jednorazowo na nowej maszynie

```bash
gpg_git_setup
```

Czyta fingerprint slotu podpisu **z karty** (nie z repo — nic tu nie jest
zaszyte na sztywno), pobiera klucz publiczny (URL z karty →
`$GPG_PUBKEY_URL` → keyserver, patrz [[Fd-155-Git-Signing]]), tworzy stuby,
nadaje ultimate trust, ustawia `user.signingkey`/`commit.gpgsign`/
`tag.gpgSign` w **stubie** `~/.gitconfig` (patrz [[Git-Config-Template]]).

## 2. Sprawdź, że działa

```bash
gpg_card_test
```

Próbny podpis — poprosi o PIN karty (raz na sesję `gpg-agent`) i/lub
dotyk, w zależności od ustawień karty. Nic nie zapisuje.

## 3. Commituj normalnie

```bash
git commit -m "feat: coś"
# -> PIN (raz na sesję agenta) + dotyk, jeśli karta go wymaga
git log --show-signature -1
```

## Rozwiązywanie problemów

```bash
gpg_card_status          # surowy status karty
gpg_agent_restart         # po przepięciu klucza między portami/maszynami
gpg_card_use_pcscd         # gdy pcscd blokuje kartę ("Card not present")
```

## Wyłączenie na tej maszynie

```bash
gpg_git_disable
```

## Zobacz też

- [[Fd-155-Git-Signing]] — pełna dokumentacja modułu, wszystkie funkcje.
- [[Git-Config-Template]] — dlaczego ustawienia lądują w stubie, nie w szablonie.
- [[Ex-Ssh-Sk-Signing]] — alternatywa dla kluczy bez apletu OpenPGP.
