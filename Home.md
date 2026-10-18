# koziolek-configuration

Osobista konfiguracja środowiska powłoki — aliasy bash, funkcje, skróty git,
hooki, konfiguracje usług. Ładowana z `~/.bashrc` przez `main.sh` tego repo.

## Strony

- [[Architektura]] — ogólna architektura: punkt wejścia, podsystemy
  bash/git/services/tmux, `get_and_build`, bootstrap pakietów, testy.
- [[Konteksty]] — system wykrywania kontekstu systemu (Ubuntu/Debian/macOS/
  Vanilla OS/WSL/RedHat) i warstwy nadpisań per-system.

## Dokumentacja techniczna — `bash/` (core)

- [[Bash-Functions]] — `bash_functions.sh`: `source_directory`/`source_if_exists`,
  `parse_git_branch`, `check_workspace`, `update_asdf`, `reload_config`.
- [[Bash-Exports]] — zmienne środowiskowe, `PATH`, `DOCKER_CLI`/`DOCKER_COMPOSE`, SDKMAN.
- [[Bash-Aliases]] — aliasy wspólne (per-system w [[Konteksty]]).
- [[Bash-Colors]] — zmienne `$C_*`, `supports_colors`.
- [[Bash-Completion]] — dopełnianie bash/git/asdf/Maven/`mvnd`, lazy-loading.
- [[Bash-History]] — konfiguracja historii powłoki.
- [[Bash-Misc]] — `checkwinsize`, lazy-load `thefuck`.
- [[Bash-Chat]] — `dżepetto`, klient CLI ChatGPT.
- [[Bash-Start-Window]] — `run_tmux`/`resize_to_full`/`print_logo` przy starcie okna.
- [[Bash-Customs]] — `install_lib` per-maszyna (shunit2, BashMan, fix-comp...).

## Dokumentacja techniczna — `bash/functions.d/`

- [[Fd-000-Startup]] — `resize_to_full`/`run_tmux`/`print_logo`/`supports_colors` (nieeksportowane, tylko na czas ładowania `.bashrc`).
- [[Fd-005-Messages]] — komunikaty wielojęzyczne: tablice `MSG_*` w `bash/messages/`, wybór języka.
- [[Fd-010-Log]] — `log_info`/`log_warn`/`log_error`/`log_man`, `print_stack_trace`.
- [[Fd-015-Prompt]] — `are_you_sure`/`yes_or_no` (interaktywne y/n).
- [[Fd-020-Process]] — `make_me_sudo`/`unmake_me_sudo`, `exterminatus`, `who_use_port`, `reswap`.
- [[Fd-030-Java]] — `turn_async_profiler_on`/`_off`, `java_clear`.
- [[Fd-040-Docker]] — `check_container_status`, `check_compose_status`, `start_compose_services`.
- [[Fd-085-Text]] — `to_ascii`/`to_kebab_case`/`to_dot_case`/`remove_special`.
- [[Fd-090-Image]] — `heif_to_png`, `resize_png`/`resize_jpg`.
- [[Fd-095-Misc]] — `install_lib`, `weather`, `generate_month_dirs`, `tmux_dump`.
- [[Fd-096-Apt-Trust]] — `refresh_apt_gpg_keys`.
- [[Fd-100-Get-And-Build]] — `get_and_build`/`gab`, system pluginów `gab_plugins/`.
- [[Fd-110-Git-Context]] — `git_context`, plik `~/.config/git-context`.
- [[Fd-120-Net-Diag]] — `netconf_diag`, diagnostyka zrywanych połączeń.
- [[Fd-130-Screen]] — `detect_display_env`, `fake_poweroff`.
- [[Fd-140-Diagnostic]] — `hwinfo`, `run_diagnostic` (most do `fix-comp`).
- [[Fd-150-Fido2]] — klucze FIDO2/U2F: PIN, biometria, rejestracja do sudo.
- [[Fd-155-Git-Signing]] — podpisywanie commitów: GPG-karta (OpenPGP) + SSH-sk (FIDO2 bez OpenPGP), dwa backendy.
- [[Fd-157-Maven-Signing]] — podpisywanie artefaktów Mavena: JAR/PKCS11 (aplet PIV) + GPG software (Maven Central), dwa backendy.
- [[Fd-160-Cron]] — `cron_list`/`cron_add`/`cron_remove`/`cron_edit`/`cron_schedule`: konfiguracja crontaba (cudze zadania tylko do odczytu).

## Dokumentacja techniczna — `services/`

- [[Services-Functions]] — `services_functions.sh`: orkiestracja
  konfiguracji usług (nginx/postgres/nexus, certyfikaty JVM).
- [[Nginx-Ssl-Setup]] — `prepare_cert`, self-signed TLS dla domowego serwera.
- [[Nexus-Key-Setup]] — `prepare_key`, sekret Nexusa.

## Dokumentacja techniczna — `git/`

- [[Git-Functions]] — `git_functions.sh`: mechanizm `git fun`, tworzenie
  gałęzi, `git_vomit`/`git_bleeh`, `git_armageddon`.
- [[Hub-Functions]] — `hub_functions.sh`: integracja z GitHubem przez `hub`.
- [[Git-Aliases]] — pełna tabela `git <alias>` → polecenie.
- [[Git-Hook-Multihooks-Template]] — dispatcher wielu skryptów na jeden hook.
- [[Git-Hook-Conventional-Commit]] — walidacja formatu wiadomości commita.
- [[Git-Hook-No-Main-Commit]] / [[Git-Hook-No-Dev-Commit]] — blokada commitów na wybraną gałąź.
- [[Git-Hook-Add-Branch-To-Commit-Msg]] — dopisanie nazwy gałęzi do wiadomości commita.
- [[Git-Config-Template]] — model stub + generated dla `~/.gitconfig`.

## Dokumentacja techniczna — `tmux/`

- [[Tmux-Main]] — symlink `~/.tmux.conf`.
- [[Tmux-Session-Init]] — layout startowy sesji `main`.
- [[Tmux-Conf]] — ustawienia tmux.

## Dokumentacja techniczna — `packages/` + bootstrap

- [[Pkg-Apt-Packages]] / [[Pkg-Brew-Packages]] / [[Pkg-Yum-Packages]] — wspólne listy pakietów.
- [[Pkg-Prepare-Workspace]] — klon repo do `~/workspace/<projekt>`.
- [[Pkg-Link-Claude-Skills]] — podlinkowanie skilli Claude Code z `klaudyna` do `~/.claude/skills`.
- [[Pkg-Verify-And-Run-Script]] — weryfikacja sumą kontrolną przed uruchomieniem instalatora.
- [[Pkg-Fixes-Runner]] — rejestr napraw `fixes.d` + runner `run_fixes` (#144).
- [[Pkg-Fixes-Apply]] — `apply_fixes <faza>`: wołanie napraw z `install.sh`/`update.sh`.
- [[Pkg-Fixes-Check]] — `fixes_check`: tylko-do-odczytu wejście dla crona/monitoringu.
- [[Pkg-Dkms-Fix]] / [[Pkg-Gpg-Fix]] / [[Pkg-Stale-Sources-Fix]] / [[Pkg-Sysusers-Fix]] — fixy w rejestrze.
- [[Pkg-Git-Bug]] — instalacja/aktualizacja `git-bug` bez sudo.
- [[Pkg-Calibre-Deps]] — zależności calibre (`libxcb-cursor`) przed instalatorem.
- [[Pkg-Initial-Ubuntu]] / [[Pkg-Initial-Mac]] / [[Pkg-Initial-Redhat]] / [[Pkg-Initial-Vanilla]] — instalacja początkowa per system.
- [[Pkg-Update-Ubuntu]] / [[Pkg-Update-Mac]] / [[Pkg-Update-Redhat]] / [[Pkg-Update-Vanilla]] — aktualizacja per system.
- [[Install-Sh]] — bootstrap dla świeżej maszyny (`curl | bash`).
- [[Initial-Packages-Sh]] / [[Update-Packages-Sh]] — dispatchery dla repo już sklonowanego.

## Dokumentacja techniczna — `test/`

- [[Test-Guide]] — jak uruchamiać testy, konwencje mockowania, CI.

## Przykłady

Przepisy end-to-end łączące kilka funkcji/modułów do konkretnego celu —
nie API reference (to jest wyżej, w „Dokumentacja techniczna").

- [[Ex-Git-Hooks-Setup]] — setup nowego projektu git z hookami z `git/hook/`.
- [[Ex-Fido2-Sudo]] — klucz U2F/FIDO2 jako metoda logowania do `sudo`.
- [[Ex-Fido2-Fingerprint]] — konfiguracja odcisku palca na kluczu sprzętowym.
- [[Ex-Fido2-Browser-Webauthn]] — klucz FIDO2 w przeglądarce (WebAuthn): 1Password, snap confinement.
- [[Ex-Gpg-Card-Signing]] — podpisywanie commitów kluczem GPG z karty OpenPGP.
- [[Ex-Ssh-Sk-Signing]] — podpisywanie commitów kluczem SSH z FIDO2 (bez OpenPGP).
- [[Ex-Gpg-Sw-Key-Create]] — tworzenie i eksport softwarowego klucza GPG (bez karty).
- [[Ex-Gpg-Sw-Git-Signing]] — podpisywanie commitów softwarowym kluczem GPG.
- [[Ex-Jar-Maven-Signing]] — podpisywanie JAR-ów w buildzie Mavenem kluczem PIV.
- [[Ex-Jar-Sw-Signing]] — podpisywanie JAR-ów softwarowym keystore JKS (bez karty).
- [[Ex-Gpg-Sw-Signing]] — podpisywanie artefaktów Mavena (Maven Central) softwarowym kluczem PGP.
- [[Ex-Git-Context-Switch]] — przełączanie tożsamości git (praca/prywatne) per-repo.
- [[Ex-Gab-New-Plugin]] — dodanie nowego systemu budowania do `get_and_build`.
- [[Ex-Cron]] — zadania cron: `cron_add`, harmonogramy po polsku/angielsku, lista i usuwanie.
- [[Ex-Diagnostics]] — `hwinfo`/`run_diagnostic`/`netconf_diag` — kiedy które.
- [[Ex-Bootstrap-Machine]] — bootstrap nowej maszyny od zera (`install.sh`).
