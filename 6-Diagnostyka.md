# 6. Diagnostyka

## Tryb konsolowy bez GUI

Automatyzacja (w tym agent AI) nie klika w przyciski `MainForm`. `Program.cs`
ma tryb konsolowy. **Każdy przełącznik jest bezpieczny**: albo woła
produkcyjny kod z `dryRun: true` na sztywno w `DiagRunner.cs` (nie da się tego
zmienić z linii poleceń), albo tylko czyta.

| Przełącznik | Co robi |
|---|---|
| `--diag-active` | Reguła kasowania (dry-run) na aktywnym rysunku, **wszystkie widoki** |
| `--diag-mark "[Mark]"` | To samo, ale otwiera rysunek po Mark (`SetActiveDrawing(d, true)` — na ekranie) |
| `--diag-find-candidates` | Bez argumentu. Skanuje CAŁY model bez otwierania rysunków, loguje rysunki z choć jednym kandydatem do usunięcia. Woła prawdziwą `RemoveAxisDimensions`, więc respektuje oba guardy. Dla trafień liczy też braki wymiaru wcięcia, promienie do rozciągnięcia i ściany odrzucone filtrem kąta (końce, na których „Wstaw” nic nie doda). **Trwa ponad 10 minut** — uruchamiać w tle z wyjściem do pliku |
| `--diag-notch-fill-dryrun "[Mark]"` | `NotchPilot.InsertMissing` w dry-run — dokładnie to, co zrobiłby przycisk „Wstaw”, z widokiem (`Origin`), do którego trafiłby każdy wymiar |
| `--diag-notch-insert-dryrun "[Mark]"` | Starsza metoda: `InsertWidth`/`InsertLength` dla każdego wymiaru do osi. Druga, niezależna weryfikacja tych samych liczb |
| `--diag-notch-raw "[Mark]"` | Wszystkie ściany cięcia w każdym widoku, obie cięciwy z pełnym `X;Y;Z`, flaga `płaska(Z≈0)`, profil części, oś części (`GetCenterLine` — łuk ma wiele punktów), kąt cięcia każdej ściany i czy filtr kąta ją przepuszcza. Bez filtra płaskości |
| `--diag-notch` | Geometria bryły części na aktywnym rysunku (ściany, pętle, kandydaci) |
| `--diag-notch-match "[Mark]"` | Dopasowanie wymiar do osi → najbliższa ściana cięcia |
| `--diag-dimension-style` | Wszystkie istniejące wymiary na aktywnym rysunku: wartość, `StartPoint`/`EndPoint`, `UpDirection`, `Distance`, `Attributes`. Najlepszy niezależny odczyt „co naprawdę jest na rysunku” po insercie albo kasowaniu |
| `--diag-view-objects "[Mark]"` | Typy wszystkich obiektów w każdym widoku |
| `--diag-connection "[Mark]"` | Typ i strony `Connection` w każdym widoku |
| `--diag-view-bounds "[Mark]"` | Rozmiar arkusza/widoku, bounding box, długości wektorów układu, skala, bryła części przeliczona na arkusz, wymiary z `Up`/`Distance` (2026-10-01: dowód, że lokalne +Y widoku = +Y arkusza; pierwotnie research „czy wymiar wychodzi poza arkusz” — porzucony) |

Log leci na `stdout` (`> plik.txt 2>&1`). Uwaga: przy przekierowaniu polskie
znaki mogą wyjść jako `?`/krzaczki — to kodowanie konsoli (cp1250), nie błąd
danych. Czytać przez `iconv -c -f cp1250 -t utf-8` — **bez `-c` iconv urywa
wyjście** na znaku spoza cp1250 (`≈` w `--diag-notch-raw`).

Diagnostyka liczy geometrię tym samym kodem co przyciski (`NotchPilot`), więc
jej wynik to dokładnie to, co zrobiłby program — nie osobna kopia.

**Porównanie dwóch buildów** (np. po refaktorze bez zmiany reguł): zbudować
wersję sprzed zmian do osobnego katalogu (`dotnet build -c Debug
-p:Platform=x64 -o <katalog>`), puścić te same tryby na obu dla kilku rysunków
i porównać **surowe bajty** wyjścia (`diff`), nie przefiltrowane przez iconv.
Tak sprawdzony refaktor z 2026-09-29: wszystkie tryby identyczne.

Widok w logu dry-runu, kąt cięcia, oś części i kolumna ścian odrzuconych
filtrem kąta są od v0.3.4. Od tej wersji też przełącznik z `"[Mark]"` na rysunku nieaktualnym względem modelu
wypisuje komunikat „zaktualizuj go w Tekli” zamiast wywalić się wyjątkiem
— diagnostyka sama rysunku nie aktualizuje, bo to byłaby zmiana.

`--diag-active`/`--diag-mark` idą po WSZYSTKICH widokach (Picker wymaga
GUI) — inaczej niż przycisk, który działa na jednym widoku.

Przed przebudowaniem: `taskkill /F /IM RoAxisDimensionRemover.exe`.
Szczególnie przy zawieszonym `Picker.PickPoint` — `taskkill` to jedyne
wyjście.

## Log kasowania — jak czytać

| Linia | Co mówi |
|---|---|
| `Rysunek typu AssemblyDrawing - narzędzie działa tylko na rysunkach pojedynczej części…` | Guard typu rysunku. Nic nie sprawdzono dalej |
| `Ten widok nie zawiera części o profilu RO…` | Guard profilu. `TouchesAxis` się nie odpalił |
| `[diag] wymiar dotyka osi, ale ma N mm własnej długości (>300 mm)…` | Filtr długości własnej — normalne dla wymiaru całkowitej długości |
| `[diag] wymiar dotyka osi (X mm), ale nie leży w obrębie ścięcia…` | Warunek „w obrębie ścięcia” (od v0.3.6) — typowo całkowita długość krótkiej rury |
| `Znaleziono wymiar do osi (X mm).  DimensionSet=…` | Kandydat w dry-run. Na żywo słowo zmienia się na `Kasuję` |
| `Brak wymiarów do osi w tym widoku - nic do usunięcia.` | Widok bez kandydatów |
| `Gotowe. Widoków: N, znalezionych kandydatów do usunięcia: M.` | Podsumowanie (tryb konsolowy) |
| `Brak połączenia z Teklą…` | `GetConnectionStatus()` = false. Tekla uruchomiona? `TSAppConfigPatcherTask` w `.csproj`? |

## Log wstawiania — jak czytać

| Linia | Co mówi |
|---|---|
| `Rysunek typu … - wymiar wcięcia wstawiam tylko na rysunkach pojedynczej części…` | Guard typu rysunku |
| `[dry-run] brakująca długości/szerokości wcięcia: wstawiłbym X mm, Start=… End=…` | Brak, który zostałby uzupełniony |
| `Wstawiono brakującą … wcięcia X mm, potwierdzone ponownym odczytem widoku.` | Sukces — wymiar przeczytany z powrotem z widoku |
| `…zwróciły true, ale ponowny odczyt widoku NIE znalazł…` | Fałszywy sukces Tekli. Nic się nie utrwaliło |
| `WSTRZYMANO …: ta cięciwa wychodzi płasko w więcej niż jednym widoku` | Niejednoznaczne — program nie zgaduje |
| `WSTRZYMANO …: nie znam kierunku osi belki` | Część nie jest `TSM.Beam` — bez osi nie da się policzyć kierunku |
| `WSTRZYMANO …: nie znaleziono istniejącego wymiaru jako wzorca stylu` | Ani w tym, ani w innym widoku nie ma żadnego wymiaru (styl od v0.3.13 z pliku, warunek został) |

Brak jakiegokolwiek wpisu dla części = nic nie brakuje (albo kąt cięcia
< 6,5°; do v0.3.4: < 10°).

## Środowisko testowe

Model testowy ma ~19 tys. części, a licencja pozwala zapisać najwyżej 2500 —
**zapis modelu się nie udaje**, więc zmiany na rysunkach znikają po
zamknięciu. Dla testów to wygodne (nic się nie utrwala), ale nie mylić z
błędem programu.

Model ma ~2300 rysunków, więc `--diag-find-candidates` trwa **ponad 10
minut** (2026-09-30: ponad godzinę — Tekla urosła do 6 GB). Do porównania
reguł przed/po wystarczy `--diag-find-candidates <plik>` z listą Mark (po
jednym w linii): skanuje tylko te rysunki i loguje każdy wymiar — 61
rysunków w 4,5 minuty. Nie uruchamiać go jako jednego polecenia z limitem czasu (np. w
narzędziu agenta) — w tle, z wyjściem do pliku, i czytać plik po skończeniu.
Wynik z 2026-09-29: 74 rysunki z kandydatami do usunięcia, na 22 z nich
promień do rozciągnięcia.

Przełączniki z `"[Mark]"` nie otwierają ponownie rysunku, który już jest
aktywny (od 2026-09-29) — wcześniej `SetActiveDrawing` przeładowywał go i
cofał niezapisane zmiany operatora. Patrz [Fakty o API Tekli](5-API-Tekli).
