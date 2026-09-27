# `bash/functions.d/130_function_screen.sh`

`detect_display_env` — wspólna detekcja środowiska graficznego, na której
opierają się `resize_to_full` ([[Fd-000-Startup]]) i `fake_poweroff`
(ten plik) — żeby żadna z nich nie powtarzała własnej heurystyki.

## `detect_display_env`

Zwraca (przez `echo`) jedno słowo: `gnome`, `sway`, `wlroots`, `x11`,
`wayland` — albo pustą linię i status `1`, gdy nierozpoznane. Na macOS
`contexts/darwin.sh` cieniuje ją, żeby zawsze zwracała `"darwin"` (patrz
[[Konteksty|Contexts]]).

**Kluczowa decyzja projektowa**: sprawdza `$WAYLAND_DISPLAY`/
`$XDG_SESSION_TYPE` **przed** `$DISPLAY` — bo pod Wayland Xwayland i tak
ustawia `$DISPLAY=:0` (widoczne np. w kontenerze `apx` Vanilla OS), więc
heurystyka "`$DISPLAY` ustawione → X11" jest fałszywa i kierowałaby
narzędzia X11 (`xdotool`) do sesji, która ich nie obsługuje. W obrębie
Waylanda: GNOME (przez `gdbus`) ma pierwszeństwo, potem `sway`
(`swaymsg`), potem `wlroots` ogólnie (`wlopm`), fallback goły `"wayland"`.

## `fake_poweroff {off|on}`

Wygasza ekran i **automatycznie wybudza** go po ruchu myszy/klawiszu —
odpowiednik "zablokuj ekran bez blokowania sesji". Sterowanie per
środowisko (przez `detect_display_env`):

| Środowisko | Wygaszanie | Uwaga |
|---|---|---|
| `gnome` | `gdbus` → `org.gnome.Mutter.DisplayConfig` `PowerSaveMode` | **nie** `SetPowerSaveMode` — ta metoda nie istnieje (potwierdzone realnym błędem `UnknownMethod`) |
| `x11` | `xset dpms force off` | ma natywny DPMS — budzi się sam, bez watchera |
| `sway`/`wlroots` | `wlopm --off` per output | `wlr-output-power-management` |

**Auto-wybudzenie** (watcher w tle, wszystkie środowiska poza `x11` —
X11 ma własny DPMS): `libinput debug-events`, wymaga pakietu
`libinput-tools` **i** członkostwa w grupie `input` (`sudo usermod -aG
input $USER` + relogin — nie da się zastosować w trakcie trwającej sesji).
Brak jednego z warunków → `log_warn` + fallback **bez** auto-wybudzenia,
nie twardy błąd — ekran i tak się wygasza, tylko trzeba go ręcznie
przywrócić (`fake_poweroff on`).

PID watchera trzymany w `/tmp/fake-poweroff.pid`, kasowany przy
wybudzeniu (ręcznym albo automatycznym).

## Zobacz też

- [[Fd-000-Startup]] — `resize_to_full`, drugi konsument `detect_display_env`.
- [[Konteksty|Contexts]] — cieniowanie `detect_display_env` na macOS.
