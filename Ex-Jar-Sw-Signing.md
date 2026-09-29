# Przykład: podpisywanie plików JAR softwarowym keystore JKS

Cel: `mvn package` (albo ręczne `jar_sw_sign`) podpisuje JAR-y kluczem z
lokalnego pliku keystore (JKS), bez karty/PKCS11. Self-signed klucz — nie
GPG (`jarsigner` nie skonsumuje surowego klucza PGP, to inny mechanizm
niż [[Ex-Gpg-Sw-Signing]]).

> Masz kartę z apletem PIV? [[Ex-Jar-Maven-Signing]] jest bezpieczniejszy
> — klucz nigdy nie opuszcza karty. Ten przykład jest na sytuację, gdy się
> nie da (czysty FIDO2, np. Thetis BioFP+, albo brak karty w ogóle).

## 1. Wygeneruj klucz w lokalnym keystore

```bash
jar_sw_generate signkey "Jan Kowalski"
```

`keytool -genkeypair` (RSA 3072, self-signed, ważność domyślnie 1095 dni
— trzeci argument opcjonalny nadpisuje). Hasło keystore/klucza **pytane
interaktywnie** (bez `-storepass`/`-keypass` w argv/historii powłoki —
ten sam wzorzec co PIN karty PKCS11). Zapisuje:

- keystore: `~/.config/git-configuration-signing/jar-sw-keystore.jks`
  (override `$JAR_SW_KEYSTORE`)
- config: `~/.config/git-configuration-signing/jar-sw.cfg` (alias,
  ścieżka keystore) — domyślne dla `jar_sw_sign`/`jar_sw_maven_setup`

## 2. Podłącz do Mavena

```bash
jar_sw_maven_setup
```

Wystawia profil `jar-sw-signing` (`jarsigner.storetype=JKS`,
`jarsigner.keystore`, `jarsigner.alias`) w `~/.m2/settings.xml` — **bez**
ruszania reszty pliku (patrz [[Fd-157-Maven-Signing]]).

## 3. Build

```bash
cd moj-projekt-maven
mvn package
# -> jarsigner podpisuje JAR-y, hasło keystore/klucza pytane interaktywnie
```

Projekt musi mieć `maven-jarsigner-plugin` w `pom.xml` skonfigurowany do
czytania property expressions `jarsigner.*` — ta sama, standardowa
konfiguracja co przy PKCS11 ([[Ex-Jar-Maven-Signing]]).

## Ręczne podpisanie pojedynczego JAR-a (poza Mavenem)

```bash
jar_sw_sign target/moj-projekt.jar
jar_verify target/moj-projekt.jar
```

`jar_verify` jest **wspólny** dla wszystkich backendów (PKCS11, JKS) —
`jarsigner -verify` nie musi wiedzieć, jak podpis powstał.

## Współistnienie z podpisem przez PIV/GPG

Jeśli na tej samej maszynie masz też [[Ex-Jar-Maven-Signing]] (profil
`jar-hw-signing`) albo [[Ex-Gpg-Sw-Signing]] (profil `gpg-sw-signing`),
wszystkie trzy profile żyją w jednym `~/.m2/settings.xml` bez konfliktu —
różne oznaczone bloki, różne property.

## Wyłączenie

```bash
jar_sw_maven_disable    # usuwa tylko profil jar-sw-signing, reszta settings.xml zostaje
```

## Zobacz też

- [[Fd-157-Maven-Signing]] — pełna dokumentacja modułu.
- [[Ex-Jar-Maven-Signing]] — podpis JAR-a przez PKCS11/PIV, sprzętowy
  odpowiednik tego przykładu.
- [[Ex-Gpg-Sw-Signing]] — inny cel (artefakty Maven Central przez
  `maven-gpg-plugin`), inny mechanizm (PGP, nie JKS/X.509).
