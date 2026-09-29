# Przykład: podpisywanie plików JAR w buildzie Mavenem kluczem z karty PIV

Cel: `mvn package` automatycznie podpisuje wynikowe JAR-y kluczem z
aplet**u PIV** karty (YubiKey 5, Nitrokey 3), bez zmian w `pom.xml`
per-projekt.

> **Wymaga apletu PIV** — X.509 cert + klucz RSA/EC wygenerowany NA
> karcie. Klucze czysto FIDO2 bez PIV (te same z [[Ex-Ssh-Sk-Signing]])
> **nie obsłużą** tego przykładu.

## 1. Jednorazowo na maszynie z podpiętą kartą

```bash
jar_pkcs11_setup
```

Znajduje moduł OpenSC (`opensc-pkcs11.so`), weryfikuje że na karcie jest
certyfikat do podpisu, zapisuje
`~/.config/git-configuration-signing/pkcs11.cfg`. Wypisuje wykryty alias
certu (albo prosi o `JAR_PKCS11_ALIAS`, jeśli na karcie jest więcej niż
jeden cert — patrz [[Fd-157-Maven-Signing]]).

## 2. Sprawdź, że działa

```bash
jar_pkcs11_status    # sloty + certy widoczne przez PKCS11
jar_pkcs11_test       # sign+verify tymczasowego jara, cały łańcuch naraz
```

## 3. Podłącz do Mavena

```bash
jar_maven_setup
```

Wystawia `jarsigner.*` jako domyślnie aktywny profil `jar-hw-signing` w
`~/.m2/settings.xml` — **bez** ruszania reszty pliku (mirrory/servery
Nexusa, jeśli tam są, zostają nietknięte, patrz [[Fd-157-Maven-Signing]]).

## 4. Build

Projekt musi mieć `maven-jarsigner-plugin` w `pom.xml`
(skonfigurowany do czytania property expressions `jarsigner.*` —
standardowa konfiguracja tego pluginu, żadnych zmian specyficznych dla
tego repo):

```bash
cd moj-projekt-maven
mvn package
# -> jarsigner podpisuje JAR-y, PIN karty pytany interaktywnie (nie w argv)
```

## Ręczne podpisanie pojedynczego JAR-a (poza Mavenem)

```bash
jar_sign target/moj-projekt.jar
jar_verify target/moj-projekt.jar
```

Kilka certów na karcie? Wylistuj aliasy i wskaż jawnie:

```bash
jar_sign --list                              # aliasy dostępne na karcie
jar_sign --key MOJ_ALIAS target/moj-projekt.jar
```

## Wyłączenie

```bash
jar_maven_disable    # usuwa tylko profil jar-hw-signing, reszta settings.xml zostaje
```

## Zobacz też

- [[Fd-157-Maven-Signing]] — pełna dokumentacja modułu.
- [[Services-Functions]] — kontekst Nexusa w `~/.m2/settings.xml`.
- [[Ex-Ssh-Sk-Signing]] / [[Ex-Gpg-Card-Signing]] — podpisywanie **commitów**, inny mechanizm.
- [[Ex-Gpg-Sw-Signing]] — podpisywanie **artefaktów Mavena** (Maven
  Central) softwarowym kluczem PGP, gdy nie masz karty z apletem PIV.
- [[Ex-Jar-Sw-Signing]] — podpisywanie **samego JAR-a** softwarowym
  keystore JKS (bez PGP, bez Maven Central) — najbliższy odpowiednik tego
  przykładu bez karty.
