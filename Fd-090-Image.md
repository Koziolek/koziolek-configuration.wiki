# `bash/functions.d/090_function_image.sh`

Konwersja i skalowanie obrazów prosto z powłoki.

## Funkcje

### `heif_to_png`

Konwertuje **wszystkie** pliki `*.heic` w bieżącym katalogu do PNG
(`heif-convert`, wymaga `libheif-examples`/`libheif` — patrz
`packages/commons/apt_packages.sh`/`packages/mac/brew_packages.sh`). Brak plików
`.heic` → komunikat i `return 0` (nie błąd — pusty katalog to poprawny
stan, nie problem).

### `resize_png [PLIK] [SKALA]` / `resize_jpg [PLIK] [SKALA]`

Skalują obraz **w miejscu** (`convert PLIK -resize SKALA% PLIK`,
ImageMagick) — nadpisują oryginał, bez kopii zapasowej. `SKALA` musi być
liczbą całkowitą 1-100 (domyślnie `50`), inaczej `log_error` + `return 1`.
Bez podanego pliku — przetwarzają **wszystkie** pliki danego typu w
bieżącym katalogu (`resize_jpg` łapie `.jpg`/`.jpeg`/`.JPG`/`.JPEG`).

**Uwaga:** operacja niszcząca — brak `PLIK` = masowa, nieodwracalna
zmiana wszystkich pasujących plików w katalogu.

## Zobacz też

Brak bezpośrednich zależności z resztą repo — samodzielny moduł
narzędziowy.
