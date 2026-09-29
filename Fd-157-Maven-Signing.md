# `bash/functions.d/157_function_maven_signing.sh`

Podpisywanie **artefaktów Mavena** — trzy alternatywne backendy w jednym
pliku, bo wszystkie w końcu piszą do tego samego `~/.m2/settings.xml`
przez te same helpery manipulacji XML-em (sekcja "`~/.m2/settings.xml` —
wspólne helpery" niżej):

- **JAR/PKCS11** (`jar_*`) — `jarsigner -storetype PKCS11` przez moduł
  OpenSC (`opensc-pkcs11.so`), eksponujący aplet **PIV** karty jako
  keystore JCA. Klucz prywatny nigdy nie opuszcza karty.
- **JAR software** (`jar_sw_*`) — self-signed klucz w zwykłym keystore
  JKS na dysku (`keytool`), dla maszyn bez apletu PIV. Weryfikacja
  (`jar_verify`) identyczna niezależnie od backendu.
- **GPG software** (`gpg_sw_*`/`gpg_maven_*`) — podpis PGP
  (`maven-gpg-plugin`, publikacja na Maven Central przez Sonatype
  Central), dla maszyn/kluczy bez apletu PIV/OpenPGP. Klucz prywatny leży
  w zwykłym keyringu `~/.gnupg`, chroniony tylko passphrase. Ten sam
  klucz (`gpg_sw_generate`) reużywa też [[Fd-155-Git-Signing]]#GPG-software
  do podpisu **commitów** — inny cel, ten sam klucz.

Mechanizm niezależny od [[Fd-155-Git-Signing]] (ta dotyczy podpisywania
**commitów**, nie artefaktów budu).

> **Klucze czysto FIDO2 bez apletu PIV/OpenPGP** (Thetis BioFP+, Titan —
> te same z [[Fd-155-Git-Signing]]#SSH-sk) **nie obsłużą żadnego** z
> powyższych backendów — FIDO2 to challenge-response, nie generyczny
> RSA/EC/EdDSA sign oracle; `pcscd` nie zobaczy takiego klucza jako
> smartcard reader (samo HID FIDO2, bez warstwy CCID). Jeśli karta MA
> aplet OpenPGP, do artefaktów Mavena lepszy jest
> [[Fd-155-Git-Signing]]#`gpg_git_setup` (sprzętowy) niż `gpg_sw_*` tutaj
> (softwarowy) — klucz wtedy nigdy nie opuszcza karty.

## JAR / PKCS11

Dwa poziomy setupu:

1. `jar_pkcs11_setup` — na maszynie z podpiętą kartą: znajdź moduł
   OpenSC, zweryfikuj cert na karcie, zapisz `pkcs11.cfg`.
2. `jar_maven_setup` — wystawia `jarsigner.*` jako domyślnie aktywny
   profil Mavena w `~/.m2/settings.xml`, żeby `maven-jarsigner-plugin` w
   `pom.xml` dowolnego projektu podpisywał JAR-y automatycznie przy `mvn
   package`/`verify`, bez zmian per-projekt.

| Funkcja | Działanie |
|---|---|
| `jar_pkcs11_setup` | znajdź moduł, zweryfikuj cert, zapisz `~/.config/git-configuration-signing/pkcs11.cfg` |
| `jar_pkcs11_status` | sloty + certy/klucze widoczne przez PKCS11 (`pkcs11-tool -L -O`) |
| `jar_pkcs11_test` | sign + verify na tymczasowym jarze — sanity check całego łańcucha |
| `jar_sign [-l\|--list] [-k\|--key ALIAS] PLIK.jar [alias]` | podpisz ręcznie (poza Mavenem), bez `-storepass` w argv |
| `jar_verify [-l\|--list] PLIK.jar` | `jarsigner -verify -verbose -certs` |
| `jar_maven_setup` | upsert profilu `jar-hw-signing` w `~/.m2/settings.xml` |
| `jar_maven_disable` | usuń ten profil (kontenery `<profiles>`/`<activeProfiles>` zostają) |

### Auto-detekcja modułu i aliasu

`_jar_pkcs11_module_path` szuka `opensc-pkcs11.so` po znanych ścieżkach
(Linux: `/usr/lib/x86_64-linux-gnu/`, `/usr/lib64/`...; macOS:
`$HOMEBREW_PREFIX/lib/`), override `$JAR_PKCS11_MODULE`.
`_jar_pkcs11_detect_alias` bierze **jedyny** cert na karcie (`pkcs11-tool
-O --type cert`, pole `label`) — przy zero albo kilku certach wymaga
jawnego aliasu (argument albo `$JAR_PKCS11_ALIAS`).

### `jar_sign` — bez `-storepass` w argv

```bash
jarsigner -storetype PKCS11 -providerClass sun.security.pkcs11.SunPKCS11 \
    -providerArg "$cfg" -keystore NONE "$jar" "$alias"
```

PIN wpisywany **interaktywnie** przez prompt providera — ten sam wzorzec
co PIN FIDO2 ([[Fd-150-Fido2]]) i PIN kluczy SSH-sk
([[Fd-155-Git-Signing]]): nigdy w argumentach/historii powłoki.

### `-l/--list` i `-k/--key` — wybór aliasu, gdy na karcie jest kilka certów

`jar_sign -l` / `jar_verify -l` wylistowują wszystkie aliasy (label) certów
widoczne na karcie (`_jar_pkcs11_list_aliases`) — w przeciwieństwie do
`_jar_pkcs11_detect_alias` (używanej do auto-detekcji, gdy alias nie podano)
nie błądzi przy więcej niż jednym certe, tylko pokazuje wszystkie. `jar_sign
-k ALIAS`/`--key ALIAS` wskazuje jawnie, którego użyć — stary drugi argument
pozycyjny (`jar_sign PLIK.jar ALIAS`) nadal działa dla kompatybilności
wstecznej; `-k` ma pierwszeństwo, jeśli podane są oba.

Profil `jar-hw-signing` ustawia property expressions czytane wprost przez
`maven-jarsigner-plugin`: `jarsigner.keystore=NONE`,
`jarsigner.storetype=PKCS11`, `jarsigner.providerClass=sun.security.pkcs11.SunPKCS11`,
`jarsigner.providerArg=<pkcs11.cfg>`, `jarsigner.alias=<wykryty>`.

## JAR software

Dla maszyn bez apletu PIV — klucz self-signed w zwykłym pliku JKS zamiast
na karcie.

| Funkcja | Działanie |
|---|---|
| `jar_sw_generate ALIAS CN [dni_ważności]` | `keytool -genkeypair` (RSA 3072, self-signed), zapisuje keystore + `jar-sw.cfg` |
| `jar_sw_sign PLIK.jar [alias]` | podpisz ręcznie, bez `-storepass`/`-keypass` w argv |
| `jar_sw_maven_setup [alias] [keystore]` | upsert profilu `jar-sw-signing` w `~/.m2/settings.xml` |
| `jar_sw_maven_disable` | usuń ten profil |

```bash
keytool -genkeypair -alias "$alias" -keyalg RSA -keysize 3072 \
    -dname "CN=${cn}" -validity "$days" -keystore "$ks"
```

Hasło keystore/klucza **nigdy w argv** — `keytool`/`jarsigner` wywołane
bez `-storepass`/`-keypass` pytają o nie interaktywnie, ten sam wzorzec co
PIN PKCS11 wyżej. `jar_verify` (w sekcji JAR/PKCS11) weryfikuje podpis
niezależnie od backendu — `jarsigner -verify` nie musi wiedzieć, jak
podpis powstał, więc nie ma osobnej `jar_sw_verify`.

Profil `jar-sw-signing` ustawia `jarsigner.keystore=<ks>`,
`jarsigner.storetype=JKS`, `jarsigner.alias=<alias>` — inny profil niż
`jar-hw-signing`/`gpg-sw-signing`, więc wszystkie trzy mogą współistnieć
w jednym `~/.m2/settings.xml`.

Zmienne: `JAR_SW_KEYSTORE` (override ścieżki do `jar-sw-keystore.jks`).

## GPG software (Maven Central)

Jedno polecenie na cały proces:

```bash
gpg_sw_setup
```

1. Generuje klucz (`gpg_sw_generate`) — pyta o imię/nazwisko + email,
   passphrase przez zwykły pinentry gpg-agent (ten sam hook co
   [[Fd-155-Git-Signing]]'s `_gpg_pinentry_setup`).
2. Klucz ląduje w lokalnym keyringu `~/.gnupg` — jedyne miejsce, w którym
   GPG w ogóle przechowuje klucze prywatne (żadnego importu do JVM
   `cacerts` — to inny mechanizm zaufania, X.509 TLS trust, niezwiązany
   z podpisem PGP).
3. Pyta o eksport na keyserver (`gpg_sw_export`) — `ubuntu`/`openpgp`/`both`.
4. Pyta, czy dopiąć klucz do Mavena (`gpg_maven_setup`).

| Funkcja | Działanie |
|---|---|
| `gpg_sw_generate [imię i nazwisko] [email]` | generuje klucz (domyślnie `ed25519`, tylko `sign`, ważność `2y`), wypisuje fingerprint na stdout, zapisuje w configu |
| `gpg_sw_list_keys` | `gpg --list-secret-keys --keyid-format=long` |
| `gpg_sw_export <keyid> [ubuntu\|openpgp\|both]` | eksport klucza publicznego na keyserver |
| `gpg_maven_setup [keyid]` | upsert profilu `gpg-sw-signing` w `~/.m2/settings.xml` (`gpg.keyname`) |
| `gpg_maven_disable` | usuń ten profil (kontenery `<profiles>`/`<activeProfiles>` zostają) |
| `gpg_sw_setup` | orkiestrator — generuje + eksportuje + (opcjonalnie) dopina do Mavena |

### Generowanie klucza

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
`_jar_pkcs11_module_path` wyżej), żeby capture przez `$(...)` dostał
czysty fingerprint.

### Eksport na keyserver

- **`ubuntu`** — `gpg --keyserver hkps://keyserver.ubuntu.com --send-keys`
  (klasyczny SKS-owy HKP, publikuje UID-y od razu).
- **`openpgp`** — `keys.openpgp.org`, przez **VKS API**
  (`gpg --export | curl -T - https://keys.openpgp.org/vks/v1/upload`), nie
  przez `--send-keys`. **UID-y (adresy email) zostają niezweryfikowane i
  niewidoczne w wyszukiwaniu**, dopóki nie potwierdzisz linku z maila,
  który stamtąd przyjdzie — to normalne zachowanie tego keyservera, nie
  błąd konfiguracji.

### Profil `gpg-sw-signing`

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
pluginu, patrz przykład w `devtools-maven-extension/pom.xml`). Inny profil
niż `jar-hw-signing`/`jar-sw-signing`, więc **wszystkie mogą współistnieć**
w jednym `~/.m2/settings.xml`.

Klucz z `gpg_sw_generate` nadaje się też do podpisu **commitów** —
[[Fd-155-Git-Signing]]#GPG-software (`gpg_sw_git_setup`) reużywa ten sam
keyid, inny cel.

### Zmienne GPG software (pomijają interaktywne pytania `gpg_sw_setup`)

Ten sam wzorzec co `GIT_ASSUME_YES` w [[Git-Functions]]:

| Zmienna | Działanie |
|---|---|
| `GPG_SW_NAME`, `GPG_SW_EMAIL` | pomijają pytania o dane klucza |
| `GPG_SW_KEY_ALGO` (domyślnie `ed25519`) | algorytm klucza |
| `GPG_SW_KEY_USAGE` (domyślnie `sign`) | zastosowanie klucza |
| `GPG_SW_KEY_EXPIRE` (domyślnie `2y`) | ważność |
| `GPG_SW_EXPORT_TARGET` (`ubuntu`\|`openpgp`\|`both`\|`none`) | pomija pytanie o eksport |
| `GPG_SW_MAVEN_CONFIRM` (`T`/`n`) | pomija pytanie o konfigurację Mavena |

## `~/.m2/settings.xml` — wspólne helpery (`_maven_settings_*`)

`~/.m2/settings.xml` może już mieć realną konfigurację (mirrory/servery
Nexusa — patrz [[Services-Functions]]). Żadna z funkcji **nigdy nie
parsuje/przepisuje całego pliku** (np. `xml.etree.ElementTree` w Pythonie
kasowałby komentarze przy reserializacji — realne ryzyko cichej utraty
czyjejś konfiguracji). Zamiast tego: trzy warstwy czystej manipulacji
tekstem (prywatne funkcje, testowane bezpośrednio, bez mocków), **wspólne
dla wszystkich trzech backendów** tego pliku — `jar_maven_setup` (profil
`jar-hw-signing`), `jar_sw_maven_setup` (profil `jar-sw-signing`) i
`gpg_maven_setup` (profil `gpg-sw-signing`):

1. `_maven_settings_ensure_skeleton` — tworzy minimalny
   `<settings></settings>`, **tylko** jeśli pliku jeszcze nie ma / jest
   pusty.
2. `_maven_settings_ensure_container FILE TAG` — dopisuje pusty
   `<profiles></profiles>`/`<activeProfiles></activeProfiles>` przed
   `</settings>`, **tylko** jeśli taki kontener jeszcze nie istnieje
   (`grep -qF` przed wstawieniem).
3. `_maven_settings_upsert_marked_block FILE MARKER CLOSE_TAG CONTENT` —
   usuwa (jeśli jest) i wstawia od nowa blok otoczony
   `<!-- MARKER:BEGIN/END -->` tuż przed pierwszym `</CLOSE_TAG>`.
   Idempotentne — powtórne wywołanie z tą samą treścią podmienia
   poprzedni blok, nie duplikuje go.

`jar_maven_disable`/`jar_sw_maven_disable`/`gpg_maven_disable` usuwają
tylko swój oznaczony blok (`_maven_settings_remove_marked_block`) —
kontenery `<profiles>`/`<activeProfiles>` zostają, nawet puste, reszta
pliku nietknięta.

> Nazwane `_maven_settings_*`, nie `_jar_*` (jak przed połączeniem 157 z
> dawnym `158_function_gpg_sw_signing.sh`) — dawna nazwa sugerowała, że
> to infra JAR-specific, mimo że od zawsze obsługiwała też profil GPG.
> Merge obu backendów do jednego pliku był okazją, żeby to sprostować i
> jednocześnie usunąć ukrytą zależność międzyplikową (dawny `158` polegał
> na tym, że `157` ładuje się wcześniej alfabetycznie).

## Zmienne

`JAR_PKCS11_MODULE` (override ścieżki modułu), `JAR_PKCS11_ALIAS`
(override auto-detekcji), `JAR_SW_KEYSTORE` (override keystore JKS),
`MAVEN_SETTINGS` (override `~/.m2/settings.xml`, wspólne dla wszystkich
backendów, głównie do testów).

## Testy

`test/unit/test_maven_signing.sh` (61 testów) —
`pkcs11-tool`/`jarsigner`/`keytool`/`jar`/`gpg`/`curl` mockowane w PATH;
blok manipulacji `~/.m2/settings.xml` testowany na **realnych plikach**,
bez mocków (to czysta manipulacja tekstem) — zweryfikowane, że cudza
zawartość (komentarze, mirrory Nexusa) nigdy nie jest ruszana, i że
wszystkie trzy profile (`jar-hw-signing`, `jar-sw-signing`,
`gpg-sw-signing`) współistnieją bez nadpisywania się.

## Zobacz też

- [[Fd-155-Git-Signing]] — podpisywanie **commitów** (inny mechanizm,
  inny cel); stąd wzorzec "PIN/passphrase nigdy w argv", tu reużywany
  klucz `gpg_sw_generate` do podpisu commitów softwarowym GPG.
- [[Services-Functions]] — `~/.m2/settings.xml`/Nexus, kontekst dlaczego
  ten plik jest traktowany tak ostrożnie.
- [[Ex-Jar-Maven-Signing]] / [[Ex-Jar-Sw-Signing]] / [[Ex-Gpg-Sw-Key-Create]]
  / [[Ex-Gpg-Sw-Signing]] — przykłady end-to-end.
