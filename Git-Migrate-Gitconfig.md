# `git/migrate_gitconfig.sh`

Jednorazowy skrypt migrujący `~/.gitconfig` ze starego modelu (pełna
regeneracja jednego pliku z szablonu przy każdym starcie powłoki) na nowy
model stub + generated opisany w [[Git-Config-Template]].

```bash
bash git/migrate_gitconfig.sh
```

## Bezpieczna do wielokrotnego uruchomienia

- Jeśli stub już istnieje i wskazuje na `.gitconfig.generated` (czyli
  maszyna już jest zmigrowana) — wypisuje potwierdzenie i kończy, nic nie
  rusza.
- Jeśli `~/.gitconfig` **w ogóle nie istniał** — po prostu tworzy nowy
  stub, tak jak zrobiłby to `git/main.sh` na świeżej maszynie.
- Jeśli `~/.gitconfig` istniał w **starym** formacie — robi pełną migrację
  (patrz niżej).

## Migracja starego pliku

1. **Kopia zapasowa** oryginału **zanim cokolwiek zostanie ruszone**:
   `~/.gitconfig.pre-migration-<timestamp>`.
2. Renderuje świeżą wersję szablonu do `.gitconfig.generated` (ta sama
   logika co `git/main.sh`).
3. **Wykrywa ręczne zmiany** — porównuje pary klucz=wartość starego pliku
   (`git config --includes -l --file <backup>`) ze świeżo wyrenderowanym
   szablonem (`comm -23`), żeby znaleźć ustawienia, których świeży szablon
   by nie dał. Porównanie przez `git config -l`, **nie** przez diff
   surowego tekstu — odporne na różnice formatowania/wcięć, poprawnie
   obsługuje sekcje.
4. Zapisuje nowy stub (`[include]` do `.generated`), a wykryte różniące
   się ustawienia przenosi do stuba przez `git config --file "$STUB" key
   value` — trafiają do poprawnych sekcji jako **structured override**,
   nie jako wklejony na oślep surowy tekst.

Jeśli stary plik był identyczny z szablonem (brak ręcznych zmian) —
migracja kończy się bez punktu 4, z odpowiednim komunikatem.

## Zobacz też

- [[Git-Config-Template]] — docelowy model stub + generated, pełne
  wyjaśnienie *dlaczego*.
