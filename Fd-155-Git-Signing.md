# `bash/functions.d/155_function_git_signing.sh`

Podpisywanie **commitów git** — dwa alternatywne backendy w jednym pliku:
ten sam cel, inny sprzęt. Wybór zależy wyłącznie od tego, czy klucz ma
aplet OpenPGP:

- **GPG-karta** (`gpg_card_*`/`gpg_git_*`) — klucz **prywatny** żyje
  wyłącznie na karcie (aplet OpenPGP card — YubiKey 5, Nitrokey 3/Pro,
  Token2, Thetis Pro...), nigdy na dysku.
- **SSH-sk** (`ssh_sk_*`) — klucz `ed25519-sk` **resident** na kluczu
  FIDO2 **bez** apletu OpenPGP (Thetis BioFP/BioFP+, Titan, Security Key
  NFC...).

> `gpg_git_setup` i `ssh_sk_git_setup` **wzajemnie się nadpisują** (oba
> ustawiają `gpg.format` w `~/.gitconfig`) — na maszynie aktywna jest
> jedna metoda naraz, ta ostatnio skonfigurowana. Podpisywanie
> **artefaktów Mavena** (JAR/PKCS11, GPG software) to inny cel — patrz
> [[Fd-157-Maven-Signing]]. Zarządzanie samym kluczem FIDO2 (PIN,
> biometria, sudo) — [[Fd-150-Fido2]].

## GPG-karta

Na każdej maszynie potrzebny jest tylko klucz publiczny + "stub"
wskazujący na kartę, więc każda maszyna podpisuje **tym samym** kluczem
po jednorazowym `gpg_git_setup`.

| Funkcja | Działanie |
|---|---|
| `gpg_git_setup` | jednorazowo: import klucza publicznego + stuby, ultimate trust, `user.signingkey`/`commit.gpgsign`/`tag.gpgSign` w `~/.gitconfig` |
| `gpg_card_status` | status karty (`gpg --card-status`) |
| `gpg_card_import_pubkey` | sam import klucza publicznego i stubów (bez zmian w git) |
| `gpg_card_test` | próbny podpis — sprawdza kartę, PIN, pinentry i dotyk |
| `gpg_git_disable` | wyłącza podpisywanie na tej maszynie |
| `gpg_agent_restart` | restart `gpg-agent` + `scdaemon` (po przepięciu klucza) |
| `gpg_card_use_pcscd` | `disable-ccid` + `pcsc-shared` w `~/.gnupg/scdaemon.conf` — gdy pcscd blokuje kartę |

### `gpg_card_import_pubkey` — skąd bierze klucz publiczny

Fingerprint **nie jest** zaszyty w repo — czytany z karty (`gpg
--card-status --with-colons`, rekord `fpr:`, patrz `_gpg_card_signing_fpr`).
Klucz publiczny pobierany kolejno z: **URL zapisany na karcie** →
`$GPG_PUBKEY_URL` (domyślnie `https://github.com/Koziolek.gpg`) →
keyserver `$GPG_KEYSERVER` (domyślnie `hkps://keys.openpgp.org`). Po
imporcie: `gpg --card-status` tworzy stuby ("shadowed private key" — gpg
wie, że prywatna część jest na karcie), a `gpg --import-ownertrust`
nadaje kluczowi **ultimate trust** (inaczej `git log --show-signature`
marudzi na własnym kluczu).

`_gpg_card_field` odwraca escapowanie `:` w wartościach (`\x3a`/`%3a` →
`:`), które `gpg --with-colons` stosuje do URL-i.

### `gpg_git_setup` — dokąd trafia konfiguracja

```bash
git config --global user.signingkey "${fpr}!"   # "!" = dokładnie TEN podklucz
git config --global gpg.format openpgp
git config --global gpg.program "$(command -v gpg)"
git config --global commit.gpgsign true
git config --global tag.gpgSign true
```

Trafia do **stuba** `~/.gitconfig`, nie do `git_config.template`
([[Git-Config-Template]]) — maszyna bez karty i tak nie podpisze, więc
nie ma sensu włączać tego globalnie w szablonie renderowanym na każdej
maszynie.

### Pinentry

`_gpg_pinentry_setup` (prywatna) — na Linuksie no-op (gpg-agent sam
wybiera curses/gnome3 przez `$GPG_TTY`, ustawiane w [[Bash-Exports]]).
`contexts/darwin.sh` cieniuje ją na `pinentry-mac` (patrz
[[Konteksty]]) — dopisuje `pinentry-program` do
`~/.gnupg/gpg-agent.conf` idempotentnie i restartuje `gpg-agent`.

### `_gpg_card_require` — wzorzec stderr

Pobiera status karty na stdout do dalszego parsowania; diagnostyka (brak
karty, podpowiedź `gpg_card_use_pcscd`) idzie **na stderr** — ten sam
wzorzec co `_fido2_resolve_device` w [[Fd-150-Fido2]], z tego samego
powodu (funkcja wołana jako `status=$(_gpg_card_require)`).

## SSH-sk

Klucz jest **resident** (discoverable credential) z aplikacją
`$SSH_SK_APPLICATION` (domyślnie `ssh:git-signing`), więc każda maszyna
odtwarza z urządzenia **ten sam** klucz (`ssh-keygen -K`) — nic nie trzeba
kopiować. Domyślnie z `verify-required`: podpis wymaga weryfikacji
użytkownika (odcisk palca na BioFP; starsze OpenSSH mogą zamiast tego
pytać o PIN klucza).

| Funkcja | Działanie |
|---|---|
| `ssh_sk_key_create [EMAIL]` | **raz**: tworzy klucz na urządzeniu + stub `~/.ssh/id_ed25519_sk_git` |
| `ssh_sk_git_setup [EMAIL]` | na każdej maszynie: odtwarza stub (jeśli brak), `allowed_signers`, `gpg.format=ssh` + `commit.gpgsign`/`tag.gpgSign` w `~/.gitconfig` |
| `ssh_sk_key_load` | samo odtworzenie stuba z urządzenia (wybór po aplikacji, inne resident keys pomijane) |
| `ssh_sk_test [EMAIL]` | próbny podpis + weryfikacja przez `allowed_signers` |
| `ssh_sk_github_upload` | **raz**: klucz publiczny jako *signing key* na GitHubie (`gh`) → commity "Verified" |
| `ssh_sk_git_disable` | wyłącza podpisywanie na tej maszynie (stub zostaje) |
| `ssh_sk_use_existing PLIK [EMAIL]` | podpis **istniejącym** kluczem `-sk` (np. do logowania na GitHub); odmawia kluczy z dysku |

### `ssh_sk_key_load` — jak odróżnia klucze na urządzeniu

`ssh-keygen -K` ściąga **wszystkie** resident keys z urządzenia naraz,
nazywając pliki `id_ed25519_sk_rk[_<aplikacja bez "ssh:">][_<user>]`.
Domyślna aplikacja `ssh:` **nie dodaje segmentu** do nazwy — wtedy funkcja
bierze tylko dokładne `id_ed25519_sk_rk` (wariant z `_<user>` byłby nie
do odróżnienia od klucza innej aplikacji). Dla niestandardowej aplikacji
(np. `git-signing`, domyślne `$SSH_SK_APPLICATION`) dopasowuje
`id_ed25519_sk_rk_git-signing[_<user>]*`.

### `ssh_sk_git_setup` — allowed_signers i konfiguracja git

Dopisuje wpis do `~/.config/git/allowed_signers` (format:
`<email> namespaces="git" <typ> <klucz>`) — potrzebne do **lokalnej**
weryfikacji (`git log --show-signature`, `git verify-commit`), idempotentnie
(`grep -qF` przed dopisaniem). Ustawia w stubie `~/.gitconfig` (patrz
[[Git-Config-Template]]): `gpg.format ssh`, `user.signingkey <plik>`,
`gpg.ssh.program`, `gpg.ssh.allowedSignersFile`, `commit.gpgsign`/
`tag.gpgSign true`.

### `ssh_sk_use_existing` — tylko klucze sprzętowe

Sprawdza typ klucza publicznego (`sk-ssh-ed25519@openssh.com` /
`sk-ecdsa-sha2-nistp256@openssh.com`) — zwykły klucz z dysku **odrzuca**,
bo złamałby zasadę "prywatny klucz tylko w urządzeniu". Po sukcesie
wypisuje (`log_warn`/`log_man`) gotową linię do wklejenia w `~/.senv`
(`export SSH_SK_KEY_FILE=...`), żeby kolejne funkcje w tej i przyszłych
sesjach używały tego samego pliku.

### PIN nigdy w argv

`ssh_sk_key_create`/`ssh_sk_key_load` proszą o PIN klucza **interaktywnie**
(sam `ssh-keygen` pyta w terminalu) — ten sam wzorzec co
`fido2_set_pin` w [[Fd-150-Fido2]] i `-storepass` pominięte w
[[Fd-157-Maven-Signing]].

## Zmienne

`SSH_SK_KEY_FILE` (domyślnie `~/.ssh/id_ed25519_sk_git`),
`SSH_SK_APPLICATION` (domyślnie `ssh:git-signing`), `SSH_SK_VERIFY`
(`1`=domyślnie `verify-required`, `0`=wystarczy dotyk), `SSH_KEYGEN`
(override binarki — na macOS `contexts/darwin.sh` ustawia ją na `openssh`
z Homebrew, bo systemowy `ssh-keygen` Apple nie obsługuje kluczy `-sk`).

## Testy

`test/unit/test_git_signing.sh` (35 testów) — mock
`gpg`/`gpgconf`/`ssh-keygen`/`gh` w PATH, fixture zbliżona do realnego
`gpg --card-status --with-colons`, prawdziwy `git`/izolowany `HOME` do
weryfikacji faktycznego zapisu configu. Dwa osobne harnessy uruchamiania
(`_run_gpg`/`_run_ssh` — różne sygnatury, oba sourcują ten sam,
połączony plik funkcji).

## Zobacz też

- [[Fd-150-Fido2]] — analogiczny wzorzec stderr (`_fido2_resolve_device`),
  `fido2_set_pin` wymagany przed resident keys SSH-sk.
- [[Fd-157-Maven-Signing]] — podpisywanie **artefaktów Mavena**, inny cel,
  reużywa wzorca "PIN/passphrase nigdy w argv" stąd.
- [[Git-Config-Template]] — model stub + generated, dokąd trafia konfiguracja.
- [[Bash-Exports]] — `GPG_TTY`.
