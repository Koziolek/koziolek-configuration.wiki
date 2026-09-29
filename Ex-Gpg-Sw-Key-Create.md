# Przykład: tworzenie i eksport softwarowego klucza GPG

Cel: mieć w lokalnym keyringu `~/.gnupg` gotowy klucz PGP, bez karty/FIDO2
— jako podstawa pod podpis **commitów** ([[Ex-Gpg-Sw-Git-Signing]]) i/albo
podpis **artefaktów Mavena** ([[Ex-Gpg-Sw-Signing]]). Ten przykład to sam
krok "mam klucz w keyringu i na keyserverze" — bez wiązania z konkretnym
zastosowaniem.

> Masz kartę z apletem OpenPGP? Użyj zamiast tego [[Ex-Gpg-Card-Signing]]
> — klucz nigdy nie opuszcza karty. Ten przykład jest na sytuację, gdy
> sprzęt tego nie obsługuje (czysty FIDO2, np. Thetis BioFP+) albo po
> prostu nie chcesz klucza sprzętowego.

## 1. Wygeneruj klucz

```bash
gpg_sw_generate "Jan Kowalski" "jan@example.com"
```

Pyta o **passphrase** przez zwykły pinentry gpg-agent (ten sam mechanizm
co karta OpenPGP — PIN/passphrase nigdy nie trafia do argv/historii
powłoki). Domyślnie `ed25519`, tylko podpis (`sign`, bez subklucza
szyfrującego), ważność `2y` — nadpisywalne przez `GPG_SW_KEY_ALGO`/
`GPG_SW_KEY_USAGE`/`GPG_SW_KEY_EXPIRE`.

Wypisuje fingerprint na stdout i zapisuje go w
`~/.config/git-configuration-signing/gpg-sw.cfg` — domyślny `keyid` dla
`gpg_sw_git_setup`/`gpg_maven_setup`, gdy nie podasz go jawnie:

```bash
fingerprint=$(gpg_sw_generate "Jan Kowalski" "jan@example.com")
echo "$fingerprint"
```

## 2. Sprawdź, co masz w keyringu

```bash
gpg_sw_list_keys
cat ~/.config/git-configuration-signing/gpg-sw.cfg
```

## 3. Eksportuj na keyserver (opcjonalnie)

```bash
gpg_sw_export "$fingerprint" both   # ubuntu + keys.openpgp.org
```

- **`ubuntu`** (`keyserver.ubuntu.com`) — publikuje od razu.
- **`openpgp`** (`keys.openpgp.org`, VKS API) — UID (adres email) zostaje
  **niewidoczny w wyszukiwaniu**, dopóki nie potwierdzisz linku z maila,
  który stamtąd przyjdzie.

Pomiń ten krok, jeśli klucz jest tylko do lokalnego podpisu (commity w
prywatnym repo, artefakty niepublikowane na Maven Central) — eksport na
keyserver ma sens głównie wtedy, gdy ktoś inny musi zweryfikować podpis
bez wcześniejszej wymiany klucza ręcznie.

## Co dalej

Gotowy klucz jest wielokrotnego użytku:

- [[Ex-Gpg-Sw-Git-Signing]] — podpisz nim commity git.
- [[Ex-Gpg-Sw-Signing]] — podepnij go do `maven-gpg-plugin` (Maven Central).

## Kopiowanie klucza na inną maszynę

Softwarowy klucz **nie przenosi się sam** między maszynami (w
przeciwieństwie do karty/FIDO2). Ręczny eksport/import:

```bash
# na maszynie źródłowej
gpg --export-secret-keys --armor "$fingerprint" > klucz-prywatny.asc
# przenieś klucz-prywatny.asc BEZPIECZNYM kanałem (nie mailem/Slackiem
# w otwartym tekście) na docelową maszynę, potem:
gpg --import klucz-prywatny.asc
rm klucz-prywatny.asc
```

Alternatywa: wygeneruj **osobny** klucz na każdej maszynie (`gpg_sw_generate`
ponownie) — prostsze zarządzanie, ale wtedy podpisy z różnych maszyn mają
różne fingerprinty.

## Zobacz też

- [[Fd-157-Maven-Signing]] — pełna dokumentacja `gpg_sw_generate`/`gpg_sw_export`.
- [[Fd-155-Git-Signing]] — sekcja GPG software, `gpg_sw_git_setup`.
- [[Ex-Gpg-Card-Signing]] — alternatywa sprzętowa, klucz nigdy nie opuszcza karty.
