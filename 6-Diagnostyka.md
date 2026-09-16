# 6. Diagnostyka

## Tryb konsolowy bez GUI

Automatyzacja (w tym Claude Code i inne narzędzia AI) nie klika w przycisk
`MainForm`. `Program.cs` ma więc tryb konsolowy:

```
RoAxisDimensionRemover.exe --diag-active          # aktywny rysunek w Tekli
RoAxisDimensionRemover.exe --diag-mark "[Mark]"   # otwiera rysunek po Mark, potem diagnostyka
```

`dryRun` jest w OBU wywołaniach na sztywno `true` w `DiagRunner.cs` — nie da
się tego przełączyć z linii poleceń, niezależnie od stanu `dryRun` w
`MainForm.cs`. Log leci na `stdout` — przechwyć np. `> plik.txt 2>&1` albo
uruchom w tle i przeczytaj output.

`--diag-mark` woła `SetActiveDrawing(d, true)` — otwiera rysunek na ekranie
(drugi argument `showDrawing=true`), żeby operator mógł od razu spojrzeć na
wynik. Zobacz nadrzędny `CLAUDE.md`, pułapka `SetActiveDrawing`.

Przed przebudowaniem: `taskkill /F /IM RoAxisDimensionRemover.exe`, jeśli
proces działa.

## Format logu

Przykładowy log przebiegu z klastrem 21/21 (jeden z widoków Rysunku B — patrz
[PUŁAPKA 5](4-Pulapka-5)):

```
Aktywny rysunek: [Mark] / Einzelteil ...
[diag] widok, kandydatów do osi: 2
[diag]   wartość=21.2  Start=(5775.0;0.0;0.0)  End=(5796.2;21.2;0.0)  DimensionSet=brak (samodzielny wymiar)
[diag]   wartość=21.2  Start=(5775.0;0.0;21.2)  End=(5796.2;21.2;0.0)  DimensionSet=brak (samodzielny wymiar)
[diag] klastrów po grupowaniu: 1 (progi 300 mm)
[diag]   klaster rozmiar=2  wartości=[21.2, 21.2]
Złącze: znaleziono nadmiarowy wymiar do osi (21 mm), zostaje (21 mm).
Gotowe. Widoków: 2, znalezionych kandydatów do usunięcia: 1.
```

### Jak czytać log

| Linia | Co mówi |
|---|---|
| `[diag] wymiar dotyka osi, ale ma N mm własnej długości (>300 mm) - to nie lokalny artefakt złącza, pomijam jako kandydata.` | Filtr długości własnej (v4) odrzucił wymiar całkowitej długości profilu, zanim trafił do kandydatów. To NORMALNE i oczekiwane dla wymiaru opisującego cały profil — patrz [Reguła i algorytm](2-Regula-i-Algorytm), krok 2. |
| `[diag] widok, kandydatów do osi: N` | Ile wymiarów w tym widoku przeszło `TouchesAxis` i filtr długości. `0` lub `1` = nic do zrobienia w tym widoku (patrz następna linia). |
| `[diag]   wartość=X  Start=(...)  End=(...)  DimensionSet=...` | Jeden kandydat: wyświetlana wartość (mm na papierze), współrzędne końców (jednostki modelu!), i czy należy do `StraightDimensionSet` — patrz [Fakty o API Tekli](5-API-Tekli). **To jest dane źródłowe do diagnozy PUŁAPKI 5** — kierunek pomiaru trzeba na razie wywnioskować z tego, która współrzędna się zmienia między Start i End. |
| `[diag] klastrów po grupowaniu: N (progi 300 mm)` | Ile niezależnych złączy GroupByProximity wykryło wśród kandydatów tego widoku. |
| `[diag]   klaster rozmiar=N  wartości=[...]` | Rozmiar 1 = pojedynczy wymiar, nie ruszany. Rozmiar 2+ = kandydat do usunięcia — zostaje tylko największa wartość. |
| `Złącze: znaleziono nadmiarowy wymiar do osi (X mm), zostaje (Y mm).` | W dry-run: **nic nie usunięto**, tylko zalogowano co BY zostało usunięte. W realnym uruchomieniu (`dryRun: false`) słowo zmienia się na "kasuję", i wymiar faktycznie znika. |
| `UWAGA: wymiar dotyka osi, ale nie udało się odczytać wyświetlanej wartości - pomijam go, żeby niczego nie zgadywać.` | `GetDisplayedValue` nie znalazło sparsowanej liczby w kolekcji `Dimension.Value`. Wymiar jest pomijany, nie zgadywany — sprawdź format tekstu wymiaru na rysunku. |
| `Gotowe. Widoków: N, znalezionych kandydatów do usunięcia: M.` | Podsumowanie na koniec — `M` liczy się identycznie w dry-run i na żywo. |
| `Brak połączenia z Teklą.` | `GetConnectionStatus()` zwróciło `false` — sprawdź, czy Tekla jest uruchomiona, i `TSAppConfigPatcherTask` w `.csproj` (nadrzędny `CLAUDE.md`). |
| `Brak otwartego rysunku.` | `GetActiveDrawing()` zwróciło `null` (`--diag-active`) albo `GetDrawings()` nie znalazło rysunku o podanym Mark (`--diag-mark`). |

## Zbieranie danych do naprawy PUŁAPKI 5

Krok 2 naprawy ([PUŁAPKA 5](4-Pulapka-5)) wymaga dopisania pól orientacji
(`UpDirection` i cokolwiek jeszcze opisuje kierunek pomiaru) do logu `[diag]`
obok istniejącego `DescribeDimensionSet`, a potem zebrania danych z OBU
rysunków testowych:

```
RoAxisDimensionRemover.exe --diag-mark "[Mark-rysunku-A]" > diag-a.txt 2>&1
RoAxisDimensionRemover.exe --diag-mark "[Mark-rysunku-B]" > diag-b.txt 2>&1
```

W pełni bezpieczne niezależnie od stanu `dryRun` — ten tryb nigdy nie
kasuje, patrz [Architektura](1-Architektura).
