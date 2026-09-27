# Przykład: podpisywanie commitów kluczem SSH z klucza FIDO2 (bez OpenPGP)

Cel: `git commit`/`git tag` podpisane kluczem `ed25519-sk`, dla kluczy
**bez** apletu OpenPGP (Thetis BioFP/BioFP+, Titan, Security Key NFC).
Alternatywa dla [[Ex-Gpg-Card-Signing]].

## Wariant A — nowy dedykowany klucz podpisujący

### 1. Raz, na dowolnej maszynie: utwórz klucz

```bash
fido2_set_pin               # resident keys wymagają PIN-u — patrz Ex-Fido2-Fingerprint
ssh_sk_key_create
```

Tworzy klucz **resident** (discoverable) na urządzeniu, z aplikacją
`ssh:git-signing` — nie miesza się z kluczami do logowania SSH na tym
samym urządzeniu. Stub lokalny: `~/.ssh/id_ed25519_sk_git`.

### 2. Skonfiguruj tę maszynę

```bash
ssh_sk_git_setup
```

Ustawia `gpg.format ssh`, `user.signingkey`, `allowed_signers` — w
**stubie** `~/.gitconfig` (patrz [[Git-Config-Template]]).

### 3. Sprawdź i wystaw na GitHubie

```bash
ssh_sk_test
ssh_sk_github_upload    # jednorazowo — commity dostają "Verified"
```

### 4. Każda kolejna maszyna

```bash
ssh_sk_git_setup
# -> PIN przy odtwarzaniu stuba (ssh-keygen -K), potem tylko odcisk/dotyk przy podpisie
```

Klucz jest resident — `ssh_sk_git_setup` sam odtwarza stub z urządzenia,
nic nie trzeba kopiować między maszynami.

## Wariant B — istniejący klucz (ten sam co do logowania na GitHub)

```bash
ssh_sk_use_existing ~/.ssh/id_ed25519_sk
echo 'export SSH_SK_KEY_FILE=~/.ssh/id_ed25519_sk' >> ~/.senv
ssh_sk_github_upload    # GitHub przyjmie ten sam klucz drugi raz jako signing key
```

`ssh_sk_use_existing` **odmawia** kluczy zwykłych (nie `-sk`) z dysku —
tylko klucze sprzętowe.

## Commituj normalnie

```bash
git commit -m "feat: coś"
git log --show-signature -1
```

## Uwaga: wyklucza się z GPG

`ssh_sk_git_setup` i `gpg_git_setup` ([[Ex-Gpg-Card-Signing]]) **wzajemnie
się nadpisują** (`gpg.format`) — na maszynie aktywna jest jedna metoda,
ta ostatnio skonfigurowana.

## Zobacz też

- [[Fd-156-Ssh-Sk-Signing]] — pełna dokumentacja modułu.
- [[Ex-Fido2-Fingerprint]] — PIN/biometria wymagana przed `ssh_sk_key_create`.
- [[Ex-Gpg-Card-Signing]] — alternatywa dla kart z apletem OpenPGP.
