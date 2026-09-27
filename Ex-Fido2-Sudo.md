# Przykład: klucz U2F/FIDO2 jako metoda logowania do `sudo`

Cel: `sudo` prosi o dotyk/odcisk klucza sprzętowego zamiast (albo obok)
hasła. Dwie części: konfiguracja **maszyny** (PAM, poza tym repo) i
rejestracja **klucza** (ten repo, [[Fd-150-Fido2]]).

> Konfiguracja maszyny (pakiet `libpam-u2f`, wpis `pam_u2f.so` w
> `/etc/pam.d/sudo`) to jednorazowy krok **poza tym repo** —
> `fix-comp/scripts/bezpieczenstwo/01-fido2-diagnostic.sh`. Bez tego kroku
> `fido2_register_sudo` zapisze plik, ale PAM go nie użyje.

## 1. Sprawdź podłączony klucz

```bash
fido2_list_devices
```

Wypisuje producenta/model dla każdego wykrytego klucza (dowolna marka —
Yubico, Titan, Nitrokey, SoloKeys, Feitian, Thetis...). Więcej niż jeden
klucz podłączony naraz — kolejne funkcje pokażą interaktywne menu wyboru.

## 2. Zarejestruj pierwszy klucz

```bash
fido2_register_sudo
```

Prosi o dotyk klucza (`pamu2fcfg`), zapisuje do
`~/.config/Yubico/u2f_keys` — **nadpisuje** plik, jeśli już istnieje z
wcześniejszymi wpisami (patrz ostrzeżenie w [[Fd-150-Fido2]]).

## 3. Dopisz zapasowy klucz (opcjonalnie, zalecane)

```bash
# podłącz drugi, fizycznie inny klucz
fido2_register_sudo_backup
```

**Dopisuje**, nie nadpisuje — na wypadek zgubienia/awarii pierwszego
klucza wciąż jest drugi sposób zalogowania do `sudo`.

## 4. Sprawdź rejestrację

```bash
fido2_sudo_keys_list
```

Pokazuje, ile kluczy zarejestrowano dla którego usera, bez ujawniania
pełnych handle'y kluczy publicznych.

## 5. Test

```bash
sudo -k   # wyczyść cache tokenu sudo, żeby wymusić pełne uwierzytelnienie
sudo echo test
# -> PAM prosi o dotyk klucza
```

## Zobacz też

- [[Fd-150-Fido2]] — pełna dokumentacja modułu, wszystkie funkcje.
- [[Ex-Fido2-Fingerprint]] — analogiczny przepis dla biometrii (odcisk palca).
