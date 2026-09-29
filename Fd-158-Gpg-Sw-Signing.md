# `bash/functions.d/158_function_gpg_sw_signing.sh`

Podpisywanie **artefaktów Mavena** (`maven-gpg-plugin`, publikacja na
Maven Central przez Sonatype Central — patrz np.
`devtools-maven-extension/pom.xml`, profil `deployment`) kluczem PGP
**softwarowym**. Uzupełnienie [[Fd-157-Jar-Signing]] dla maszyn/kluczy bez
apletu OpenPGP/PIV na karcie.

> Nie mylić z [[Fd-157-Jar-Signing]] — to inny mechanizm (`jarsigner`,
> X.509 cert na karcie) i inny cel (podpis samego pliku JAR). `gpg` tu
> zawsze woła binarkę `gpg`, JVM nigdy nie dotyka klucza bezpośrednio.

> **Klucz czysto FIDO2 bez apletu OpenPGP** (Thetis BioFP+, Titan — te
> same z [[Fd-156-Ssh-Sk-Signing]]/[[Fd-157-Jar-Signing]]) **nie da się**
> tu użyć — `pcscd` go nawet nie zobaczy jako smartcard reader (samo HID
> FIDO2, bez warstwy CCID). Jeśli karta MA aplet OpenPGP, użyj zamiast
> tego [[Fd-155-Gpg-Card]] (`gpg_git_setup`) — klucz wtedy nigdy nie
> opuszcza karty. Ten moduł to jedyna opcja, gdy się nie da: klucz
> prywatny leży w zwykłym keyringu `~/.gnupg`, chroniony tylko
> passphrase.

## Jedno polecenie na cały proces

```bash
gpg_sw_setup
```

1. Generuje klucz (`gpg_sw_generate`) — pyta o imię/nazwisko + email,
   passphrase przez zwykły pinentry gpg-agent (ten sam hook co
   [[Fd-155-Gpg-Card]]'s `_gpg_pinentry_setup`).
2. Klucz ląduje w lokalnym keyringu `~/.gnupg` — jedyne miejsce, w którym
   GPG w ogóle przechowuje klucze prywatne (żadnego importu do JVM
   `cacerts` — to inny mechanizm zaufania, X.509 TLS trust, niezwiązany
   z podpisem PGP).
3. Pyta o eksport na keyserver (`gpg_sw_export`) — `ubuntu`/`openpgp`/`both`.
4. Pyta, czy dopiąć klucz do Mavena (`gpg_maven_setup`).

## Funkcje

| Funkcja | Działanie |
|---|---|
| `gpg_sw_generate [imię i nazwisko] [email]` | generuje klucz (domyślnie `ed25519`, tylko `sign`, ważność `2y`), wypisuje fingerprint na stdout, zapisuje w configu |
| `gpg_sw_list_keys` | `gpg --list-secret-keys --keyid-format=long` |
| `gpg_sw_export <keyid> [ubuntu\|openpgp\|both]` | eksport klucza publicznego na keyserver |
| `gpg_maven_setup [keyid]` | upsert profilu `gpg-sw-signing` w `~/.m2/settings.xml` (`gpg.keyname`) |
| `gpg_maven_disable` | usuń ten profil (kontenery `<profiles>`/`<activeProfiles>` zostają) |
| `gpg_sw_setup` | orkiestrator — generuje + eksportuje + (opcjonalnie) dopina do Mavena |

## Generowanie klucza

```bash
gpg --quick-generate-key "$imię_nazwisko <$email>" ed25519 sign 2y
```

Domyślnie **tylko podpis** (`usage=sign`) — bez subklucza szyfrującego,
bo do `maven-gpg-plugin` szyfrowanie nie jest potrzebne. Fingerprint
odczytywany z `gpg --list-secret-keys --with-colons --fingerprint`
(pole `fpr`) i zapisywany w
`~/.config/git-configuration-signing/gpg-sw.cfg` — domyślny `keyid` dla
`gpg_maven_setup`, gdy nie podasz go jawnie.

`gpg_sw_generate` wypisuje fingerprint **na stdout** — wszystkie
`log_info`/`log_error` w tej funkcji idą na stderr (ten sam wzorzec co
`_jar_pkcs11_module_path` w [[Fd-157-Jar-Signing]]), żeby capture przez
`$(...)` dostał czysty fingerprint.

## Eksport na keyserver

- **`ubuntu`** — `gpg --keyserver hkps://keyserver.ubuntu.com --send-keys`
  (klasyczny SKS-owy HKP, publikuje UID-y od razu).
- **`openpgp`** — `keys.openpgp.org`, przez **VKS API**
  (`gpg --export | curl -T - https://keys.openpgp.org/vks/v1/upload`), nie
  przez `--send-keys`. **UID-y (adresy email) zostają niezweryfikowane i
  niewidoczne w wyszukiwaniu**, dopóki nie potwierdzisz linku z maila,
  który stamtąd przyjdzie — to normalne zachowanie tego keyservera, nie
  błąd konfiguracji.

## `gpg_maven_setup` — ten sam mechanizm co `jar_maven_setup`, inny profil

Reużywa **wprost** prywatnych helperów z [[Fd-157-Jar-Signing]]
(`_jar_ensure_settings_skeleton`/`_jar_ensure_container`/
`_jar_upsert_marked_block`/`_jar_remove_marked_block`/
`_jar_maven_settings_path`) — działa dzięki kolejności ładowania
`source_directory()` (patrz [[Architektura]]): `157 < 158` alfabetycznie,
więc te funkcje są już zdefiniowane w powłoce, zanim `158` się załaduje.
Zero duplikacji logiki manipulacji XML-em.

Profil `gpg-sw-signing` (marker `<!-- gpg-sw-signing-*:BEGIN/END -->`) —
inny niż `jar-hw-signing` z 157, więc **oba mogą współistnieć** w jednym
`~/.m2/settings.xml`:

```xml
<profile>
  <id>gpg-sw-signing</id>
  <properties>
    <gpg.keyname>DEADBEEF...</gpg.keyname>
  </properties>
</profile>
```

`gpg.keyname` to property expression, którą wprost czyta
`maven-gpg-plugin` (`<keyname>${gpg.keyname}</keyname>` w konfiguracji
pluginu, patrz przykład w `devtools-maven-extension/pom.xml`).

## Zmienne (pomijają interaktywne pytania `gpg_sw_setup`)

Ten sam wzorzec co `GIT_ASSUME_YES` w [[Git-Functions]]:

| Zmienna | Działanie |
|---|---|
| `GPG_SW_NAME`, `GPG_SW_EMAIL` | pomijają pytania o dane klucza |
| `GPG_SW_KEY_ALGO` (domyślnie `ed25519`) | algorytm klucza |
| `GPG_SW_KEY_USAGE` (domyślnie `sign`) | zastosowanie klucza |
| `GPG_SW_KEY_EXPIRE` (domyślnie `2y`) | ważność |
| `GPG_SW_EXPORT_TARGET` (`ubuntu`\|`openpgp`\|`both`\|`none`) | pomija pytanie o eksport |
| `GPG_SW_MAVEN_CONFIRM` (`T`/`n`) | pomija pytanie o konfigurację Mavena |

## Testy

`test/unit/test_gpg_sw_signing.sh` (23 testy) — `gpg`/`curl` mockowane w
PATH; blok manipulacji `~/.m2/settings.xml` sourcuje też 157 i sprawdza
współistnienie profili `gpg-sw-signing`/`jar-hw-signing`.

## Zobacz też

- [[Fd-157-Jar-Signing]] — podpisywanie samego pliku JAR (`jarsigner`,
  PKCS11/PIV); stąd reużywane helpery `~/.m2/settings.xml`.
- [[Fd-155-Gpg-Card]] — jeśli karta MA aplet OpenPGP, użyj tego zamiast
  softwarowego klucza (prywatny klucz nigdy nie opuszcza karty).
- [[Ex-Gpg-Sw-Signing]] — przykład end-to-end.
