# Przykład: podpisywanie artefaktów Mavena softwarowym kluczem PGP (Maven Central)

Cel: `mvn deploy` podpisuje artefakty (`jar`, `sources`, `javadoc`, `pom`)
kluczem PGP przez `maven-gpg-plugin`, wymagane do publikacji na Maven
Central przez Sonatype Central — bez karty z apletem PIV/OpenPGP.

> Masz kartę z apletem PIV? Do podpisu samego JAR-a użyj zamiast tego
> [[Ex-Jar-Maven-Signing]]. Masz kartę z apletem OpenPGP? Użyj
> [[Ex-Gpg-Card-Signing]] (klucz nigdy nie opuszcza karty). Ten przykład
> jest na sytuację, gdy klucz sprzętowy jest czystym FIDO2 (np. Thetis
> BioFP+) i żadne z powyższych się nie da — patrz [[Fd-157-Maven-Signing]].

## 1. Jedno polecenie na cały setup

```bash
gpg_sw_setup
```

Interaktywnie pyta o:

1. **Imię i nazwisko + email** (User ID klucza).
2. **Cel eksportu** — `ubuntu`/`openpgp`/`both`/`none`.
3. **Czy dopiąć do Mavena** — `[T/n]`.

Nieinteraktywnie (np. w automatyzacji):

```bash
GPG_SW_NAME="Jan Kowalski" GPG_SW_EMAIL="jan@example.com" \
    GPG_SW_EXPORT_TARGET=both GPG_SW_MAVEN_CONFIRM=T \
    gpg_sw_setup
```

## 2. Co się dzieje pod spodem

```bash
gpg_sw_generate "Jan Kowalski" "jan@example.com"   # -> fingerprint na stdout
gpg_sw_export "$fingerprint" both                   # ubuntu + keys.openpgp.org
gpg_maven_setup "$fingerprint"                       # profil gpg-sw-signing w settings.xml
```

`gpg_sw_generate` pyta o **passphrase** przez zwykły pinentry gpg-agent —
klucz ląduje w `~/.gnupg`, chroniony tylko tym passphrase (nie sprzętowo).

## 3. keys.openpgp.org wymaga potwierdzenia maila

Po `gpg_sw_export ... openpgp` (albo `both`) dostaniesz maila z linkiem
weryfikacyjnym dla każdego UID-a. Dopóki go nie klikniesz, adres email
klucza jest **niewidoczny w wyszukiwaniu** na `keys.openpgp.org` (sam
klucz już tam jest, ale bez powiązanej tożsamości).

## 4. Sprawdź, co wylądowało w kluczu/configu

```bash
gpg_sw_list_keys
cat ~/.config/git-configuration-signing/gpg-sw.cfg
```

## 5. Build z podpisem

Projekt musi mieć `maven-gpg-plugin` w profilu aktywowanym przy
publikacji (patrz `devtools-maven-extension/pom.xml`, profil
`deployment`):

```bash
cd moj-projekt-maven
mvn -P deployment deploy
# -> maven-gpg-plugin podpisuje jar/sources/javadoc/pom, passphrase pytany
#    interaktywnie (pinentry, --pinentry-mode loopback w konfiguracji pluginu)
```

## 6. Współistnienie z podpisem JAR przez PIV

Jeśli na tej samej maszynie masz też skonfigurowane [[Ex-Jar-Maven-Signing]]
(profil `jar-hw-signing`), oba profile żyją w jednym `~/.m2/settings.xml`
bez konfliktu — różne oznaczone bloki, różne property (`jarsigner.*` vs
`gpg.keyname`).

## Wyłączenie

```bash
gpg_maven_disable    # usuwa tylko profil gpg-sw-signing, reszta settings.xml zostaje
```

## Zobacz też

- [[Fd-157-Maven-Signing]] / [[Ex-Jar-Maven-Signing]] / [[Ex-Jar-Sw-Signing]]
  — pełna dokumentacja modułu, w tym podpis samego JAR-a przez PKCS11/PIV
  albo JKS software (inne backendy, ten sam plik).
- [[Ex-Gpg-Sw-Key-Create]] — samo generowanie/eksport klucza software, bez
  wiązania z Mavenem (ten przykład robi to jako krok 1-3 w jednym).
- [[Ex-Gpg-Sw-Git-Signing]] — ten sam klucz software do podpisu
  **commitów** zamiast/obok artefaktów Mavena.
- [[Ex-Gpg-Card-Signing]] — jeśli karta ma aplet OpenPGP, klucz nigdy nie
  opuszcza karty.
