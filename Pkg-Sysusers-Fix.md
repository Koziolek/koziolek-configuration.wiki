# `packages/vanilla/fixes.d/010_sysusers.sh`

Rozjazd wersji `systemd-sysusers` na Vanilli (Debian sid, rolling): postinst
`pcscd` używa modyfikatora `u!` w plikach `sysusers.d`, którego starszy
`systemd-sysusers` nie zna, więc instalacja pada. Dawniej
`fix_sysusers_version_skew` (`sysusers_fix.sh`), który **zawsze** pobierał i
instalował nowszy pakiet, po cichu; teraz fix w rejestrze
([[Pkg-Fixes-Runner]]).

`FIX_ID=sysusers`, `FIX_PHASE=post-update`, `FIX_CONTEXTS=vanilla`,
`FIX_NEEDS_ROOT=1`, `FIX_RISK=low`.

- **`fix_detect`** — tylko odczyt, bez sieci. `detected` wyłącznie z dodatniego
  dowodu: `systemd-sysusers --version` **< 257** **i** któryś plik `sysusers.d`
  ma modyfikator `!`. Sam nowszy sysusers w repo to nie awaria (brak fałszywych
  alarmów).
- **`fix_apply`** — nowszy `systemd-sysusers` przez `apt-get download` +
  `dpkg -i`, zanim postinst `pcscd` padnie na `u!`. Nieudany download lub
  `dpkg -i` to teraz `failed` w raporcie (wcześniej cichy).
- Przesłonięcie katalogu (testy): `FIX_SYSUSERS_DIR`.

Wołany jako `apply_fixes post-update` tuż przed `apt-get full-upgrade`: w
`vanilla/update.sh` wewnątrz `update_apt_packages`, w `vanilla/install.sh` w
`install_initial_packages` ([[Pkg-Fixes-Apply]]).

Test: `test/unit/test_sysusers_fix.sh`.

## Zobacz też

- [[Pkg-Initial-Vanilla]] / [[Pkg-Update-Vanilla]] — konsumenci.
