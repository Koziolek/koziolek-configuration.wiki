# `services/nginx/ssl/ssl_setup.sh`

Jedna funkcja: `prepare_cert` — generuje self-signed certyfikat TLS dla
domowego serwera nginx (`nginx-proxy` w `docker-compose.yaml`). Doczytywany
przez `configurate_services` przez `source_if_exists ssl_setup
$SERVICES_CONFIGURATION_DIR/nginx/ssl/` (patrz [[Services-Functions]]) —
nie jest sourcowany automatycznie przy starcie powłoki, tylko na żądanie w
trakcie konfiguracji usług.

## `prepare_cert`

```bash
prepare_cert
```

Co do zasady uruchamiane **raz** (co widać w komentarzu w kodzie), ale
bezpiecznie odpalić ponownie — po prostu wygeneruje nowy klucz/cert i
nadpisze poprzedni.

Krok po kroku:

1. `make_me_sudo` (patrz `functions.d/020_function_process.sh`) — reszta
   funkcji działa jako root, bo pisze do `$NGINX_DATA/ssl/`, katalogu
   danych usługi poza katalogiem domowym użytkownika.
2. `openssl req -x509 -nodes -days 365 -newkey rsa:2048` generuje klucz
   RSA 2048 i self-signed certyfikat w jednym kroku (`-x509`), bez hasła na
   kluczu (`-nodes`), ważny 365 dni.
   - `-subj "/C=PL/ST=Lower Silesia/L=Wroclaw/O=Home/OU=IT/CN=koziolek.home"`
     — dane certu zaszyte na sztywno (domowy serwer, nie ma potrzeby pytać
     interaktywnie).
   - `-addext "subjectAltName=DNS:koziolek.home,DNS:home,IP:127.0.0.1"` —
     bez SAN nowsze przeglądarki/klienci TLS (i JVM — patrz
     `update_sdkman_jdk_certs` w [[Services-Functions]]) odrzucają cert
     mimo poprawnego CN, bo SAN jest dziś wymagany, nie tylko CN.
3. `chmod 600` na kluczu prywatnym, `644` na certyfikacie.
4. `unmake_me_sudo`, potem `log_info` z checklistą kolejnych kroków (wpis w
   `/etc/hosts`, `docker compose up -d`, adresy usług).

Efekty uboczne (pliki):

- `$NGINX_DATA/ssl/nginx.key` — klucz prywatny.
- `$NGINX_DATA/ssl/nginx.crt` — certyfikat, tego samego pliku używa
  `update_sdkman_jdk_certs` (patrz [[Services-Functions]]) jako źródła do
  zaimportowania do `cacerts` JDK.

## Po co ten certyfikat

`docker-compose.yaml` (`services/docker/`) wystawia `nginx-proxy` na
`443:443`, terminując TLS przed `nexus`/`pgadmin` po nazwie hosta
`koziolek.home` (wpis w `/etc/hosts` na `127.0.0.1`, zgodnie z komunikatem
`prepare_cert`). To self-signed cert dla czysto domowego użytku — bez
zaufanego CA, więc każdy klient (przeglądarka, ale też JVM Mavena łączącego
się z Nexusem jako repozytorium) musi dostać ten cert jawnie zaimportowany,
inaczej odrzuci połączenie.

## Testy

Brak dedykowanego testu jednostkowego — funkcja woła prawdziwy `openssl` i
pisze do `$NGINX_DATA` przez `$SUDO`, więc nie ma tu logiki do
zamockowania w izolacji. Pośrednio weryfikowana przez
`test/Dockerfile-e2e-certs`/`test/integration/certs/test_sdkman_jdk_certs.sh`
— tam `prepare_cert` generuje **prawdziwy** certyfikat w kontenerze
testowym, a test sprawdza, że JVM go faktycznie ufa po imporcie przez
`update_sdkman_jdk_certs` (realny handshake TLS, nie tylko obecność wpisu w
keystore).

## Zobacz też

- [[Services-Functions]] — `configurate_services`, kolejność wywołań,
  `update_sdkman_jdk_certs` (konsument tego certu).
- [[Nexus-Key-Setup]] — analogiczna funkcja `prepare_key` dla sekretu
  Nexusa.
