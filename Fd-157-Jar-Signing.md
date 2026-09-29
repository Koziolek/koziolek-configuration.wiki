# `bash/functions.d/157_function_jar_signing.sh`

Podpisywanie plików JAR kluczem sprzętowym przez **PKCS11** — mechanizm
niezależny od [[Fd-155-Gpg-Card]]/[[Fd-156-Ssh-Sk-Signing]] (te dotyczą
podpisywania **commitów**, nie plików). `jarsigner -storetype PKCS11`
przez moduł OpenSC (`opensc-pkcs11.so`), eksponujący aplet **PIV** karty
jako keystore JCA. Klucz prywatny nigdy nie opuszcza karty.

> **Wymaga apletu PIV** (X.509 cert + klucz RSA/EC wygenerowany NA
> karcie — YubiKey 5, Nitrokey 3). Klucze czysto FIDO2 bez PIV (Thetis
> BioFP+, Titan — te same z [[Fd-156-Ssh-Sk-Signing]]) **nie obsłużą**
> JAR signing — FIDO2 to challenge-response, nie generyczny RSA/EC sign
> oracle przez PKCS11. Bez PIV: do podpisywania **artefaktów Mavena**
> (nie samego JAR-a przez `jarsigner`) zostaje softwarowy klucz PGP —
> patrz [[Fd-158-Gpg-Sw-Signing]].

## Dwa poziomy setupu

1. `jar_pkcs11_setup` — na maszynie z podpiętą kartą: znajdź moduł
   OpenSC, zweryfikuj cert na karcie, zapisz `pkcs11.cfg`.
2. `jar_maven_setup` — wystawia `jarsigner.*` jako domyślnie aktywny
   profil Mavena w `~/.m2/settings.xml`, żeby `maven-jarsigner-plugin` w
   `pom.xml` dowolnego projektu podpisywał JAR-y automatycznie przy `mvn
   package`/`verify`, bez zmian per-projekt.

## Funkcje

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
([[Fd-156-Ssh-Sk-Signing]]): nigdy w argumentach/historii powłoki.

### `-l/--list` i `-k/--key` — wybór aliasu, gdy na karcie jest kilka certów

`jar_sign -l` / `jar_verify -l` wylistowują wszystkie aliasy (label) certów
widoczne na karcie (`_jar_pkcs11_list_aliases`) — w przeciwieństwie do
`_jar_pkcs11_detect_alias` (używanej do auto-detekcji, gdy alias nie podano)
nie błądzi przy więcej niż jednym certe, tylko pokazuje wszystkie. `jar_sign
-k ALIAS`/`--key ALIAS` wskazuje jawnie, którego użyć — stary drugi argument
pozycyjny (`jar_sign PLIK.jar ALIAS`) nadal działa dla kompatybilności
wstecznej; `-k` ma pierwszeństwo, jeśli podane są oba.

## `jar_maven_setup` — bezpieczny insert do `~/.m2/settings.xml`

`~/.m2/settings.xml` może już mieć realną konfigurację (mirrory/servery
Nexusa — patrz [[Services-Functions]]). Funkcja **nigdy nie
parsuje/przepisuje całego pliku** (np. `xml.etree.ElementTree` w Pythonie
kasowałby komentarze przy reserializacji — realne ryzyko cichej utraty
czyjejś konfiguracji). Zamiast tego: trzy warstwy czystej manipulacji
tekstem (prywatne funkcje, testowane bezpośrednio, bez mocków):

1. `_jar_ensure_settings_skeleton` — tworzy minimalny `<settings></settings>`,
   **tylko** jeśli pliku jeszcze nie ma / jest pusty.
2. `_jar_ensure_container FILE TAG` — dopisuje pusty `<profiles></profiles>`/
   `<activeProfiles></activeProfiles>` przed `</settings>`, **tylko** jeśli
   taki kontener jeszcze nie istnieje (`grep -qF` przed wstawieniem).
3. `_jar_upsert_marked_block FILE MARKER CLOSE_TAG CONTENT` — usuwa (jeśli
   jest) i wstawia od nowa blok otoczony `<!-- MARKER:BEGIN/END -->` tuż
   przed pierwszym `</CLOSE_TAG>`. Idempotentne — powtórne wywołanie z tą
   samą treścią podmienia poprzedni blok, nie duplikuje go.

Profil `jar-hw-signing` ustawia property expressions czytane wprost przez
`maven-jarsigner-plugin`: `jarsigner.keystore=NONE`,
`jarsigner.storetype=PKCS11`, `jarsigner.providerClass=sun.security.pkcs11.SunPKCS11`,
`jarsigner.providerArg=<pkcs11.cfg>`, `jarsigner.alias=<wykryty>`.

`jar_maven_disable` usuwa tylko oznaczony blok (`_jar_remove_marked_block`)
— kontenery `<profiles>`/`<activeProfiles>` zostają, nawet puste, reszta
pliku nietknięta.

## Zmienne

`JAR_PKCS11_MODULE` (override ścieżki modułu), `JAR_PKCS11_ALIAS`
(override auto-detekcji), `MAVEN_SETTINGS` (override `~/.m2/settings.xml`,
głównie do testów).

## Testy

`test/unit/test_jar_signing.sh` (29 testów) — `pkcs11-tool`/`jarsigner`
mockowane w PATH; blok manipulacji `~/.m2/settings.xml` testowany na
**realnych plikach**, bez mocków (to czysta manipulacja tekstem) —
zweryfikowane, że cudza zawartość (komentarze, mirrory Nexusa) nigdy nie
jest ruszana, także po wielokrotnym `jar_maven_setup`/`jar_maven_disable`.

## Zobacz też

- [[Fd-155-Gpg-Card]] / [[Fd-156-Ssh-Sk-Signing]] — podpisywanie
  **commitów** (inny mechanizm, inny cel).
- [[Fd-158-Gpg-Sw-Signing]] — podpisywanie **artefaktów Mavena**
  (`maven-gpg-plugin`, Maven Central) softwarowym kluczem PGP, dla kluczy
  bez apletu PIV/OpenPGP; reużywa helperów manipulacji `~/.m2/settings.xml`
  zdefiniowanych tutaj.
- [[Services-Functions]] — `~/.m2/settings.xml`/Nexus, kontekst dlaczego
  ten plik jest traktowany tak ostrożnie.
