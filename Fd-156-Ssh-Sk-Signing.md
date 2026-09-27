# `bash/functions.d/156_function_ssh_sk_signing.sh`

Podpisywanie commitów kluczem SSH `ed25519-sk` z klucza FIDO2 **bez**
apletu OpenPGP (Thetis BioFP/BioFP+, Titan, Security Key NFC...) —
alternatywa dla [[Fd-155-Gpg-Card]] na sprzęcie, który nie obsługuje GPG.

Klucz jest **resident** (discoverable credential) z aplikacją
`$SSH_SK_APPLICATION` (domyślnie `ssh:git-signing`), więc każda maszyna
odtwarza z urządzenia **ten sam** klucz (`ssh-keygen -K`) — nic nie trzeba
kopiować. Domyślnie z `verify-required`: podpis wymaga weryfikacji
użytkownika (odcisk palca na BioFP; starsze OpenSSH mogą zamiast tego
pytać o PIN klucza).

## Funkcje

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

**`ssh_sk_git_setup` i `gpg_git_setup` ([[Fd-155-Gpg-Card]]) wzajemnie się
nadpisują** (oba ustawiają `gpg.format`) — na maszynie aktywna jest jedna
metoda naraz, ta ostatnio skonfigurowana.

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
[[Fd-157-Jar-Signing]].

## Zmienne

`SSH_SK_KEY_FILE` (domyślnie `~/.ssh/id_ed25519_sk_git`),
`SSH_SK_APPLICATION` (domyślnie `ssh:git-signing`), `SSH_SK_VERIFY`
(`1`=domyślnie `verify-required`, `0`=wystarczy dotyk), `SSH_KEYGEN`
(override binarki — na macOS `contexts/darwin.sh` ustawia ją na `openssh`
z Homebrew, bo systemowy `ssh-keygen` Apple nie obsługuje kluczy `-sk`).

## Testy

`test/unit/test_ssh_sk_signing.sh` (19 testów) — mock `ssh-keygen`/`gh` w
PATH, prawdziwy `git`, izolowany `HOME`.

## Zobacz też

- [[Fd-155-Gpg-Card]] — alternatywa dla kart z apletem OpenPGP, wzajemne
  nadpisywanie `gpg.format`.
- [[Fd-150-Fido2]] — `fido2_set_pin`, wymagany przed resident keys.
- [[Git-Config-Template]] — model stub + generated.
