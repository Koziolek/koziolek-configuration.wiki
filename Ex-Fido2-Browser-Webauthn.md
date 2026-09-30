# Przykład: podpięcie klucza FIDO2 do przeglądarki (WebAuthn) — snap nie widzi klucza

Cel: klucz sprzętowy działa jako WebAuthn/passkey w przeglądarce
(logowanie na stronach). W odróżnieniu od [[Ex-Fido2-Sudo]]/[[Fd-150-Fido2]]
(logowanie do `sudo` na tej maszynie) — to konfiguracja **poza tym repo**,
po stronie przeglądarki/systemu, ale ten sam fizyczny klucz.

## Firefox: nic nie trzeba instalować

WebAuthn/FIDO2 jest w Firefoksie **wbudowany i włączony domyślnie**
(`about:config` → `security.webauthn.*`) — żaden dodatek nie jest
potrzebny. Klucz USB/NFC/BLE obsługiwany jest wprost przez przeglądarkę.

## 1Password przechwytuje prompt

1Password ma **własny wirtualny authenticator** (zapisuje/generuje
passkeys sam) i domyślnie **przechwytuje** WebAuthn zanim dojdzie do
fizycznego klucza. Jeśli chcesz zawsze używać klucza sprzętowego:

- **Globalnie**: 1Password → Ustawienia → Security → wyłącz "Allow
  1Password to detect and fill passkeys" — WebAuthn idzie wtedy zawsze
  natywnie przez przeglądarkę.
- **Per-site**: ikonka klucza przy pasku adresu w rozszerzeniu 1Password
  → "Don't offer on this site" — zostawia 1Password aktywny wszędzie
  indziej.
- **Ad-hoc**: gdy 1Password pokaże swój popup, zignoruj go i poczekaj na
  natywny dialog przeglądarki (albo "Use a different device"/"Security
  key" w dialogu strony).

## Klucz widoczny w systemie, ale przeglądarka go nie widzi (snap)

Objaw: strona pokazuje "dotknij klucza", klucz **nie reaguje** (nie
mruga/nie wymaga dotyku).

### 1. Sprawdź, czy system w ogóle widzi klucz — poza przeglądarką

```bash
lsusb | grep -iE "yubico|fido|u2f|security key"
fido2-token -L
```

Jeśli tu pusto — problem jest fizyczny/sterownikowy (kabel, port, klucz),
nie przeglądarkowy. Jeśli klucz **jest** widoczny (jak wyżej) — dalej.

### 2. Firefox to snap? To zwykle to.

```bash
snap list firefox
```

Snapowa piaskownica **blokuje surowy dostęp USB HID** niezależnie od
uniksowych uprawnień pliku (`/dev/hidraw*` bywa `666`, ale to nic nie
daje — o dostępie decyduje cgroup/tagging snapa, nie permission bits).
Interfejs snapa `u2f-devices` (widoczny w `snap connections firefox`)
działa przez **sztywną listę** `idVendor:idProduct` zaszytą w
`/etc/udev/rules.d/70-snap.firefox.rules` (i analogicznie dla
`70-snap.thunderbird.rules`, `70-snap.chromium.rules`,
`70-snap.1password.rules`...) — nowsze/rzadsze modele (np. część kluczy
Thetis) mogą nie być na tej liście, mimo że starsze modele tej samej
marki są.

Sprawdź, czy Twój `idVendor:idProduct` (z `lsusb`) jest w regule:

```bash
grep "idVendor}==\"XXXX\"" /etc/udev/rules.d/70-snap.firefox.rules
```

Jeśli brak dopasowania (albo lista `idProduct` nie zawiera Twojego) —
snapd nie tagnie urządzenia jako dostępnego dla Firefoksa, mimo że
`u2f-devices` jest formalnie "podłączony" (`snap connections firefox`).

### 3. Dopisz własną regułę udev

```bash
cat <<'EOF' | sudo tee /etc/udev/rules.d/71-fido2-<nazwa>.rules
# <opis klucza> (idVendor=XXXX, idProduct=YYYY) — brakuje w liście snapd
# dla interfejsu u2f-devices. Osobny plik — snapd nadpisuje tylko swoje
# 70-snap.<app>.rules przy aktualizacjach, ten zostaje.
SUBSYSTEM=="hidraw", KERNEL=="hidraw*", ATTRS{idVendor}=="XXXX", ATTRS{idProduct}=="YYYY", TAG+="snap_firefox_firefox", TAG+="uaccess"
EOF
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=hidraw
```

Weryfikacja taga:

```bash
udevadm info -q property /dev/hidrawN | grep TAGS
# oczekiwane: TAGS=...:snap_firefox_firefox:...
```

Dla innych snapów z tym samym problemem (Thunderbird, Chromium, 1Password
jako snap) dopisz analogiczny `TAG+="snap_<app>_<app>"` w tej samej albo
osobnej regule — sam plik reguły może mieć wiele linii `TAG+=`.

### 4. Zrestartuj przeglądarkę **całkowicie**

Snap ustawia listę dozwolonych urządzeń w cgroupie **przy starcie
procesu** — samo zamknięcie okna nie wystarczy:

```bash
killall firefox
firefox &
```

Dopiero wtedy nowy tag jest widoczny dla działającego procesu.

## Zobacz też

- [[Fd-150-Fido2]] — zarządzanie kluczem w tym repo (PIN, biometria, sudo)
  — inny cel (logowanie do maszyny, nie do stron WWW).
- [[Ex-Fido2-Sudo]] — analogiczny setup dla `sudo`, ten sam klucz.
