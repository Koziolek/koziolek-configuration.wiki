# `packages/commons/verify_and_run_script.sh`

Jedna funkcja: `verify_and_run_script` — pobiera zdalny skrypt instalacyjny
i próbuje zweryfikować go sumą kontrolną **przed** uruchomieniem. Wspólna
dla [[Pkg-Initial-Ubuntu]]/[[Pkg-Initial-Mac]]/[[Pkg-Initial-Vanilla]]/[[Pkg-Initial-Redhat]] —
konsument w [[Pkg-Initial-Mac]]: instalator Homebrew; w pozostałych dwóch:
instalator SDKMAN.

```bash
verify_and_run_script "<opis>" "<url>" ["<gh_owner/repo>" "<sciezka>" "<ref>"]
```

## Mechanizm weryfikacji

Pobiera skrypt do pliku tymczasowego (`curl -fsSL`), potem — **jeśli**
podano `gh_owner/repo` (skrypt hostowany na GitHubie) — pyta GitHub API o
oficjalny SHA1 bloba tego pliku (`contents/<ścieżka>?ref=<ref>`) i
porównuje z lokalnie policzonym `git blob sha1` (`printf 'blob %d\0'
<rozmiar> | cat plik | sha1sum` — dokładnie ten sam algorytm, którego git
używa do adresowania obiektów, nie zwykły `sha256sum` pliku).

**Gdy suma się zgadza** — uruchamia bez pytania. **Gdy suma jest
niedostępna** (brak parametrów `gh_*`, np. dla `get.sdkman.io` — dynamiczny
endpoint, nie statyczny plik w repo) **albo się nie zgadza** — wypisuje
ostrzeżenie i **pyta użytkownika** o zgodę na kontynuację (`read ... </dev/tty`
— czyta z terminala, nie ze stdin, bo funkcja może być wołana w kontekście,
gdzie stdin jest już czymś innym zajęty). Bez zgody: `return 1`, **nic się
nie uruchamia**.

To świadomy kompromis: pełna weryfikacja tylko dla skryptów hostowanych na
GitHubie (Homebrew), dla reszty (SDKMAN) — świadoma zgoda użytkownika
zamiast ślepego zaufania **i** zamiast całkowitej odmowy uruchomienia
niezweryfikowanego kodu.

## Zobacz też

- [[Pkg-Initial-Mac]] — instalator Homebrew.
- [[Pkg-Initial-Ubuntu]] / [[Pkg-Initial-Vanilla]] — instalator SDKMAN.
