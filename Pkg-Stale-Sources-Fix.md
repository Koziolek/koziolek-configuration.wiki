# `packages/vanilla/fixes.d/005_stale_sources.sh`

Sprzątanie martwych źródeł apt na Vanilli (np. `docker.list` z suite `orchid`,
który zwraca 404). Dawniej `cleanup_stale_sources` inline w
`update_packages_vanilla.sh`, z interaktywnym `read`; teraz fix w rejestrze
([[Pkg-Fixes-Runner]]) tylko dla Vanilli.

`FIX_ID=stale-sources`, `FIX_PHASE=pre-apt`, `FIX_CONTEXTS=vanilla`,
`FIX_NEEDS_ROOT=1`, **`FIX_RISK=high`** (usuwa pliki — to jedyna zmiana
zachowania w planie #144: pytanie o zgodę przeszło z fixa do `apply_fixes`).

- **`fix_detect`** — tylko odczyt: `docker.list` istnieje **i** brak `docker`
  (Vanilla używa podmana, więc repozytorium Dockera jest zbędne, a martwy wpis
  zaśmieca `apt-get update`). Docker zainstalowany → zdrowo.
- **`fix_apply`** — `rm` listy i keyringu, potem `apt-get update`.
- **Zgoda** — fix nie pyta o nic (stdin z `/dev/null`); `apply_fixes`
  ([[Pkg-Fixes-Apply]]) pyta `[y/N]` (domyślnie nie) i dopiero wtedy przekazuje
  `--allow-high`. Odmowa → `[stale-sources] pominięto (brak zgody)`.
  `FIX_RISK=high` nigdy z crona ([[Pkg-Fixes-Check]]).
- Przesłonięcia katalogów (testy): `FIX_APT_SOURCES_DIR`, `FIX_APT_KEYRINGS_DIR`.

Test: `test/unit/test_stale_sources_fix.sh`.

## Zobacz też

- [[Pkg-Update-Vanilla]] — konsument.
- [[Pkg-Fixes-Runner]] — rejestr; kolejność: `stale-sources` (005) przed `dkms`
  (010) i `apt-gpg` (020).
