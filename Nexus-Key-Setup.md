# `services/nexus/key_setup.sh`

Jedna funkcja: `prepare_key` — generuje sekret Nexusa (klucz do szyfrowania
danych w bazie wbudowanej Nexusa) z szablonu. Doczytywany przez
`configurate_services` przez `source_if_exists key_setup
$SERVICES_CONFIGURATION_DIR/nexus/` (patrz [[Services-Functions]]).

## `prepare_key`

```bash
prepare_key
```

Renderuje `$SERVICES_CONFIGURATION_DIR/nexus/etc/keystore/nexus.secrets.json.template`
do `$NEXUS_DATA/etc/keystore/nexus.secrets.json`, podstawiając placeholder
`%%BASED_KEY%%` losowym kluczem z `openssl rand -base64 32`.

Kroki:

1. `openssl rand -base64 32` generuje losowy klucz.
2. Wczytuje szablon do zmiennej (`template_content="$(cat ...)"`) i
   podstawia placeholder **czystym parameter expansion basha**
   (`"${template_content//%%BASED_KEY%%/$generated_key}"`), **nie**
   przez `sed -i "s|X|$generated_key|g"`.
3. `make_me_sudo`, zapis przez `printf '%s' "$rendered" | $SUDO tee
   "$secret_file" > /dev/null`, `chmod 600` + `chown 200:200` (ten sam UID
   co `configurate_nexus` — obraz `sonatype/nexus3` działa jako `200:200`),
   `unmake_me_sudo`.

### Dlaczego nie `sed -i`

Komentarz w kodzie wprost to tłumaczy: `sed -i "s|X|$sekret|g"` przekazuje
sekret jako **literalny argument w `argv`** procesu `sed` — widoczny dla
innych userów na tej samej maszynie przez `ps`/`/proc/<pid>/cmdline` przez
cały czas trwania komendy. Podstawienie w bashu (parameter expansion)
dzieje się w pamięci procesu powłoki, a do pliku leci przez `stdin`
builtina `printf` w pipe (nie exec'owany osobny proces) — sekret nigdzie w
`argv` żadnego procesu się nie pojawia.

Ta sama zasada (sekret/PIN nie w argumentach/historii powłoki) pojawia się
też w module FIDO2 (`fido2_set_pin`) i modułach podpisywania (`jar_sign`
bez `-storepass`) — konsekwentny wzorzec w całym repo, nie jednorazowy
trik.

Efekt uboczny: `$NEXUS_DATA/etc/keystore/nexus.secrets.json` (tryb `600`,
właściciel `200:200`).

## Testy

Brak dedykowanego testu — funkcja pisze do `$NEXUS_DATA` przez `$SUDO` i
zależy od prawdziwego `openssl`, nie ma tu logiki do zamockowania w
izolacji (analogicznie do `prepare_cert`, patrz [[Nginx-Ssl-Setup]]).

## Zobacz też

- [[Services-Functions]] — `configurate_services`, `configurate_nexus`
  (ten sam UID `200:200`).
- [[Nginx-Ssl-Setup]] — analogiczna funkcja `prepare_cert` dla certu nginx.
