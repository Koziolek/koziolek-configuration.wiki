# Przykład: bootstrap nowej maszyny od zera

Cel: świeża maszyna (Ubuntu/Debian, macOS, Vanilla OS 2, WSL, RedHat/
CentOS/Fedora) dostaje pełną konfigurację — pakiety, `~/.bashrc`, repo
sklonowane — jedną komendą, bez ręcznego klonowania czegokolwiek.

## Ubuntu / Debian / WSL / RedHat

```bash
curl -fsSL https://raw.githubusercontent.com/Koziolek/koziolek-configuration/master/install.sh | bash
```

## macOS

Ta sama komenda co wyżej — [[Install-Sh]] sam wykrywa `darwin` i
uruchamia [[Pkg-Initial-Mac]] (instaluje Homebrew jako pierwszy krok,
jeśli brak).

## Vanilla OS 2 — inaczej, bo immutable host

Ten sam jednolinijkowiec, ale **wewnątrz subsystemu**, nie na hoście
(patrz [[Pkg-Initial-Vanilla]]):

```bash
vso shell            # albo:  apx enter
curl -fsSL https://raw.githubusercontent.com/Koziolek/koziolek-configuration/master/install.sh | bash
```

Na immutable hoście [[Install-Sh]] **odmawia** działania z czytelnym
komunikatem, zamiast próbować i wywalić się w środku instalacji pakietów.

## Co się dzieje pod spodem

1. [[Install-Sh]] wykrywa system (`bash/contexts/detect.sh`,
   [[Konteksty|Contexts]]), rozróżnia host/subsystem dla Vanilli.
2. Klonuje repo do `~/workspace/koziolek-configuration` + symlink
   `~/.koziolek-configuration` ([[Pkg-Prepare-Workspace]]).
3. Uruchamia właściwy `packages/initial_packages_<system>.sh` — instaluje
   pakiety systemowe, `asdf`, `difftastic`, SDKMAN (Java/Maven/`mvnd`),
   `gh`, Docker/Podman, nadpisuje `~/.bashrc` szablonem z repo.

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

[[Initial-Packages-Sh]]/[[Update-Packages-Sh]] robią ten sam dispatch co
[[Install-Sh]], ale lokalnie, bez sieci przy samym wykrywaniu systemu.

## Po instalacji

```bash
exec bash -l    # albo: nowy terminal
```

`~/.bashrc` wskazuje teraz na `main.sh` z repo — dalsze zmiany w repo
(`git pull` w `~/workspace/koziolek-configuration`) są widoczne po
kolejnym `reload_config`/`rc` (patrz [[Bash-Functions]]), bez ponownego
bootstrapu.

## Zobacz też

- [[Install-Sh]] — pełny opis dispatchera.
- [[Pkg-Initial-Ubuntu]] / [[Pkg-Initial-Mac]] / [[Pkg-Initial-Redhat]] /
  [[Pkg-Initial-Vanilla]] — co dokładnie instaluje każdy wariant.
- [[Konteksty|Contexts]] — wykrywanie systemu.
