# `bash/functions.d/155_function_gpg_card.sh`

Podpisywanie commitów kluczem GPG z **karty OpenPGP** (aplet OpenPGP card
— YubiKey 5, Nitrokey 3/Pro, Token2, Thetis Pro...). Klucz **prywatny**
żyje wyłącznie na karcie — nigdy na dysku. Na każdej maszynie potrzebny
jest tylko klucz publiczny + "stub" wskazujący na kartę, więc każda
maszyna podpisuje **tym samym** kluczem po jednorazowym `gpg_git_setup`.

> Klucze czysto FIDO2/U2F (np. Thetis BioFP) **nie mają** apletu OpenPGP —
> `gpg --card-status` ich nie zobaczy. Do tych służy [[Fd-156-Ssh-Sk-Signing]]
> (podpis SSH) i [[Fd-150-Fido2]] (sudo/logowanie).

## Funkcje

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
[[Konteksty|Contexts]]) — dopisuje `pinentry-program` do
`~/.gnupg/gpg-agent.conf` idempotentnie i restartuje `gpg-agent`.

### `_gpg_card_require` — wzorzec stderr

Pobiera status karty na stdout do dalszego parsowania; diagnostyka (brak
karty, podpowiedź `gpg_card_use_pcscd`) idzie **na stderr** — ten sam
wzorzec co `_fido2_resolve_device` w [[Fd-150-Fido2]], z tego samego
powodu (funkcja wołana jako `status=$(_gpg_card_require)`).

## Testy

`test/unit/test_gpg_card.sh` (16 testów) — mock `gpg`/`gpgconf` w PATH,
fixture zbliżona do realnego `gpg --card-status --with-colons`, prawdziwy
`git`/izolowany `HOME` do weryfikacji faktycznego zapisu configu.

## Zobacz też

- [[Fd-150-Fido2]] — analogiczny wzorzec stderr (`_fido2_resolve_device`).
- [[Fd-156-Ssh-Sk-Signing]] — alternatywa dla kluczy bez apletu OpenPGP.
- [[Git-Config-Template]] — model stub + generated, dokąd trafia konfiguracja.
- [[Bash-Exports]] — `GPG_TTY`.
