# `bash/functions.d/150_function_fido2.sh`

Zarządzanie kluczami sprzętowymi FIDO2/U2F — PIN, biometria, rejestracja
do `sudo` (`pam_u2f`). Działa **per klucz / per sesja**, w odróżnieniu od
konfiguracji **maszyny** (pakiety, wpis `pam_u2f.so` w `/etc/pam.d/sudo`),
która mieszka w prywatnym `fix-comp/scripts/bezpieczenstwo/01-fido2-diagnostic.sh`
(jednorazowo, poza tym repo).

Generyczne dla dowolnej marki (Yubico, Google Titan, Nitrokey, SoloKeys,
Feitian, Thetis...) — wykrywanie przez `fido2-token -L` (libfido2), **nie**
po twardo zakodowanej liście vendor ID. Przenośne Linux/macOS bez
zależności od udev/hidraw.

## Wykrywanie i wybór urządzenia

Trzy prywatne helpery: `_fido2_check_deps` (sprawdza `fido2-token`,
`pamu2fcfg`), `_fido2_all_devices` (`fido2-token -L`, ścieżki), 
`_fido2_device_desc` (opis producenta/modelu dla danej ścieżki).

**`_fido2_resolve_device`** — argument jawny → jeden wykryty klucz użyty
wprost → kilka → interaktywne menu numerowane. Wywoływana jako
`dev=$(_fido2_resolve_device ...)`, więc **wszystko** poza samą wybraną
ścieżką (menu, prompty, błędy) musi iść na stderr — inaczej ginie w
przechwyconym `$dev`, a wołająca funkcja pada po cichu (bo
`log_error`/`log_message` piszą domyślnie na stdout, patrz
[[Fd-010-Log]]). Ten sam problem "output funkcji przechwytywany przez
`$(...)`, logi muszą iść na stderr" rozwiązuje analogicznie
`_gpg_card_require` w [[Fd-155-Git-Signing]] — tam bez menu wielu urządzeń
(GPG operuje na jednej wpiętej karcie), ale z tą samą zasadą.

## Funkcje publiczne

Każda przyjmuje opcjonalny `[DEV]` — bez niego działa jak wyżej.

| Funkcja | Działanie |
|---|---|
| `fido2_list_devices` | podłączone klucze z producentem/modelem, wprost z `fido2-token -L` |
| `fido2_info [DEV]` | szczegóły klucza (`fido2-token -I`): capabilities, protokoły PIN, opcje CTAP2 |
| `fido2_set_pin [DEV]` | ustawia PIN **interaktywnie** — `fido2-token` pyta w terminalu, PIN nigdy nie trafia do argumentów ani historii powłoki |
| `fido2_change_pin [DEV]` | zmienia istniejący PIN (stary + nowy, też interaktywnie) |
| `fido2_enroll [DEV]` | nowy enrollment biometryczny (odcisk), wymaga wcześniej ustawionego PIN-u |
| `fido2_enroll_list [DEV]` | zarejestrowane odciski (template ID + nazwa) |
| `fido2_enroll_name ID NAZWA [DEV]` | nadaje/zmienia przyjazną nazwę odciskowi |
| `fido2_enroll_delete ID [DEV]` | usuwa zarejestrowany odcisk |
| `fido2_register_sudo [DEV]` | rejestruje klucz jako metodę logowania do `sudo` — **nadpisuje** `~/.config/Yubico/u2f_keys` |
| `fido2_register_sudo_backup [DEV]` | dopisuje **kolejny** (zapasowy) klucz bez nadpisania poprzednich wpisów |
| `fido2_sudo_keys_list` | ile kluczy zarejestrowano dla którego usera, bez ujawniania pełnych handle'y |

### `fido2_register_sudo` — bezpieczny zapis

Pisze do **pliku tymczasowego** (`mktemp`) i dopiero `mv` na docelowy
`u2f_keys` — błąd `pamu2fcfg` (timeout, zły PIN, odłączony klucz) w
trakcie zapisu **nie kasuje** już zarejestrowanych kluczy. Ten sam wzorzec
"zapisz do tmp, potem atomowy `mv`" pojawia się też w
`add-branch-to-commit-msg.sh` ([[Git-Hook-Add-Branch-To-Commit-Msg]]) i
`migrate_gitconfig.sh` ([[Git-Migrate-Gitconfig]]).

Ścieżka `~/.config/Yubico/u2f_keys` jest zaszyta w `pam_u2f` — nie zależy
od marki klucza.

## Zobacz też

- [[Fd-010-Log]] — dlaczego `_fido2_resolve_device` musi przekierować logi na stderr.
- [[Fd-155-Git-Signing]] — ten sam wzorzec `_resolve_device` (sekcja
  GPG-karta), i klucze FIDO2 **bez** apletu OpenPGP do podpisywania
  commitów SSH (sekcja SSH-sk).
- [[Ex-Fido2-Browser-Webauthn]] — ten sam klucz jako WebAuthn/passkey w
  przeglądarce (poza tym repo) — 1Password, snap confinement.
