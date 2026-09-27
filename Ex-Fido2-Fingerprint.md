# Przykład: konfiguracja odcisku palca na kluczu sprzętowym

Cel: klucz z czytnikiem linii papilarnych (np. Thetis BioFP) zapamiętuje
odcisk, żeby kolejne operacje (logowanie, [[Ex-Ssh-Sk-Signing|podpis
commitów SSH]]) mogły wymagać dotyku **z weryfikacją biometryczną**
zamiast samego dotyku.

## 1. Ustaw PIN klucza (wymagane przed enrollmentem)

```bash
fido2_set_pin
```

Interaktywne — `fido2-token` pyta o PIN **w terminalu**, nie przez
argument (PIN nigdy nie trafia do historii powłoki, patrz
[[Fd-150-Fido2]]). Większość kluczy CTAP2 wymaga ustawionego PIN-u, zanim
w ogóle pozwolą na enrollment biometryczny.

Klucz już ma PIN i chcesz go zmienić:

```bash
fido2_change_pin
```

## 2. Zarejestruj odcisk

```bash
fido2_enroll
```

Program każe kilkukrotnie dotknąć/zeskanować palec — buduje mapę
odcisku. Kilka podłączonych kluczy naraz → interaktywne menu wyboru
(patrz `_fido2_resolve_device` w [[Fd-150-Fido2]]).

## 3. Sprawdź i nazwij zarejestrowane odciski

```bash
fido2_enroll_list
# -> np. "1: (bez nazwy)"

fido2_enroll_name 1 "kciuk-prawy"
```

## 4. Kolejny palec (opcjonalnie)

```bash
fido2_enroll
fido2_enroll_name 2 "wskazujacy-lewy"
```

## Usuwanie

```bash
fido2_enroll_delete 2
```

## Dalej

Zarejestrowany odcisk jest gotowy do użycia jako weryfikacja przy:

- [[Ex-Fido2-Sudo]] — logowanie do `sudo`.
- [[Ex-Ssh-Sk-Signing]] — podpis commitów SSH (domyślnie
  `verify-required`, patrz [[Fd-156-Ssh-Sk-Signing]]).

## Zobacz też

- [[Fd-150-Fido2]] — pełna dokumentacja modułu.
