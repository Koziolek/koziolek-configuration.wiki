# Przykład: bootstrap nowej maszyny od zera

Cel: świeża maszyna (Ubuntu/Debian, macOS, Vanilla OS 2, WSL, RedHat/
CentOS/Fedora) dostaje pełną konfigurację — pakiety, `~/.bashrc`, repo
sklonowane — jedną komendą, bez ręcznego klonowania czegokolwiek.

## Ubuntu / Debian / WSL / RedHat

```bash
curl -fsSL https://raw.githubusercontent.com/Koziolek/koziolek-configuration/master/install.sh | bash
```

## macOS

Ta sama komenda co wyżej — dispatcher wykrywa `darwin` i
uruchamia [[Pkg-Initial-Mac]] (instaluje Homebrew jako pierwszy krok,
jeśli brak).

## Vanilla OS 2 — inaczej, bo immutable host

Ten sam jednolinijkowiec, ale **wewnątrz subsystemu**, nie na hoście
(patrz [[Pkg-Initial-Vanilla]]):

```bash
vso shell            # albo:  apx enter
curl -fsSL https://raw.githubusercontent.com/Koziolek/koziolek-configuration/master/install.sh | bash
```

Na immutable hoście dispatcher ([[Initial-Packages-Sh]]) **odmawia** działania z czytelnym
komunikatem, zamiast próbować i wywalić się w środku instalacji pakietów.

## Co się dzieje pod spodem

1. [[Install-Sh]] instaluje `git` (jeśli brak) i klonuje repo do
   `~/workspace/koziolek-configuration` + symlink `~/.koziolek-configuration`.
2. Uruchamia `initial_packages.sh` z klona ([[Initial-Packages-Sh]]) — ten
   wykrywa system (`bash/contexts/detect.sh`, [[Konteksty]]) i rozróżnia
   host/subsystem dla Vanilli.
3. Dispatcher woła właściwy `packages/<system>/install.sh` — instaluje
   pakiety systemowe, `asdf`, `difftastic`, SDKMAN (Java/Maven/`mvnd`),
   `gh`, Docker/Podman, Claude Code, calibre, `git-bug`, nadpisuje `~/.bashrc`
   szablonem z repo.

## Inna gałąź niż `master`

```bash
KOZIOLEK_REF=moja-galaz curl -fsSL \
  https://raw.githubusercontent.com/Koziolek/koziolek-configuration/master/install.sh | bash
```

## Repo już sklonowane — bez ponownego pobierania `install.sh`

```bash
cd ~/.koziolek-configuration
./initial_packages.sh    # świeża instalacja
./update_packages.sh     # aktualizacja już zainstalowanego systemu
```

[[Install-Sh]] po klonie woła właśnie [[Initial-Packages-Sh]]; ręcznie możesz
uruchomić go (albo [[Update-Packages-Sh]]) bez ponownego pobierania
`install.sh`.

## Po instalacji

```bash
exec bash -l    # albo: nowy terminal
```

`~/.bashrc` wskazuje teraz na `main.sh` z repo — dalsze zmiany w repo
(`git pull` w `~/workspace/koziolek-configuration`) są widoczne po
kolejnym `reload_config`/`rc` (patrz [[Bash-Functions]]), bez ponownego
bootstrapu.

## Zobacz też

- [[Install-Sh]] — bootstrap (klon repo + start dispatchera).
- [[Pkg-Initial-Ubuntu]] / [[Pkg-Initial-Mac]] / [[Pkg-Initial-Redhat]] /
  [[Pkg-Initial-Vanilla]] — co dokładnie instaluje każdy wariant.
- [[Konteksty]] — wykrywanie systemu.
