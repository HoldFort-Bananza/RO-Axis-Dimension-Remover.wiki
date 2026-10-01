# 2. Reguła kasowania (v6)

Cała logika w `RoAxisDimensionService.RemoveAxisDimensions`. Działa na
**jednym widoku** wskazanym przez operatora i kasuje **każdy** wymiar
spełniający regułę — bez grupowania i bez wyboru „który zostaje”.
Shift + klik (od 2026-10-01) woła tę samą metodę po kolei na każdym widoku
rysunku — reguła i guardy są te same, zmienia się tylko to, kto wybiera
widoki. Ctrl+Z cofa wtedy widok po widoku.

Dlaczego wszystkie: w miejsce wymiaru do osi wchodzi osobny
[wymiar wcięcia](9-Wymiar-Wciecia). Skoro znikają wszystkie, nie ma decyzji
„duplikat czy nie”, na której wyłożyły się v2–v4
([PUŁAPKA 5](4-Pulapka-5)). Stara logika grupowania (`GroupByProximity`,
`MinPointDistance`) została usunięta z kodu.

## Krok 0 — guardy zakresu

| Guard | Warunek przepuszczenia | Dlaczego |
|---|---|---|
| Typ rysunku | `drawing is SinglePartDrawing` | Na rysunku zespołu balustrady (śruby M16, płytki) reguła dała 14 fałszywych kandydatów — geometria detali śrubowych, nie skos rury. Reguła była projektowana tylko na rysunkach pojedynczej części. Allowlista: `CastUnitDrawing`, `GADrawing`, `MultiDrawing` nie były mierzone, więc są blokowane. |
| Profil | W widoku jest część, której `Profile.ProfileString` zaczyna się na `"RO"` | Skan całego modelu (2285 rysunków) znalazł setki trafień na blachach, dźwigarach i kątownikach — `TouchesAxis` to czysta geometria i nic nie sprawdzało profilu. Na blasze z rozstawem otworów program „znalazł” 4 zwykłe wymiary rozstawu. |

Brak połączenia z `Model` przy sprawdzaniu profilu = nic nie kasuj (nigdy
„zgaduj, że to RO”).

## Krok 1 — `TouchesAxis`

Wymiar „dotyka osi” tylko jeśli **oba** warunki:

1. **Realna głębia:** współrzędna `Z` różni się między `StartPoint` a
   `EndPoint` (o więcej niż `CoordDiffersToleranceMm`). Płaski wymiar
   (`Z` stałe) to zwykła geometria widoku 2D — promień, pozycja — nie
   artefakt skosu. To poprawka v6 (PUŁAPKA 6, patrz
   [Historia wersji](3-Historia-Wersji)).
2. **Zero na zmieniającej się współrzędnej:** `Y` różni się między końcami
   i któryś koniec ma `Y ≈ 0`, albo któryś koniec ma `Z ≈ 0`.

Przykład z żywego rysunku (ta sama para, którą v5 kasowała obie):

```
"21 mm": Start=(0;-21,20;0) End=(7,68;0;0)       Z=0 na obu końcach → płaski promień, ZOSTAJE
"8 mm":  Start=(0;-21,20;0) End=(7,68;0;21,20)   Z 0 → 21,2       → artefakt skosu, KASOWANY
```

**Znana granica (niezmierzona):** gdyby skos leżał tak, że artefakt wychodzi
płaski w `Z` (cała rozpiętość w `Y`), reguła by go nie złapała. Nie
zaobserwowane na żadnym dotąd sprawdzonym złączu.

## Krok 2 — filtr długości własnej

Wymiar dotykający osi, ale dłuższy niż `SameJointDistanceMm` między własnymi
końcami, jest pomijany. Dwuznaczność oś/powierzchnia dotyczy tylko krótkiego,
lokalnego wymiaru przy złączu — nie całkowitej długości profilu (której punkt
startowy leży na osi z definicji).

## Krok 2a — w obrębie ścięcia (od v0.3.6)

Kandydat zostaje tylko wtedy, gdy **oba** jego końce leżą wzdłuż osi rury w
obrębie jednej ściany cięcia (rzut zewnętrznej pętli ściany na oś, w układzie
widoku, tolerancja `AxisToleranceMm`). Sam filtr 300 mm nie chronił krótkich
rur: całkowita długość rury 105 mm (jeden koniec w głębi, drugi w płaszczyźnie
widoku) spełniała `TouchesAxis` i była kasowana, a „Wstaw” jej nie odtwarza.
Skan wszystkich rysunków z kandydatami: 230 → 224 kasowań, wypadły wyłącznie
wymiary sięgające poza ścięcie (cztery z nich zaczynają się w punkcie
referencyjnym na osi — całkowite długości), żaden artefakt skosu.

## Krok 3 — kasowanie

Każdy pozostały kandydat: `Delete()` (albo tylko log w dry-run), na końcu
`drawing.CommitChanges()`. Log pokazuje też `DimensionSet` kandydata — Tekla
potrafi skasować cały łańcuch wymiarów razem z jednym elementem (zaobserwowane
na żywo, patrz [Fakty o API Tekli](5-API-Tekli)).

## Stałe

| Stała | Wartość | Jednostki | Pochodzenie |
|---|---|---|---|
| `AxisToleranceMm` | 0,5 | mm | Promień profilu RO nigdy nie schodzi blisko zera, więc margines odróżnia „na osi” od „na powierzchni” nawet dla najcieńszych rur. |
| `CoordDiffersToleranceMm` | 0,01 | mm | Próg „współrzędna się różni”. Bez niego płaski wymiar (jedna współrzędna 0 na obu końcach, bo widok 2D) łapał się jako „na osi” — błąd v1. |
| `SameJointDistanceMm` | 300 | mm modelu | **Szacunek, nie pomiar**: punkty jednego złącza dzielą dziesiątki mm, osobne złącza na balustradzie zwykle metr i więcej. Do weryfikacji na kolejnych rysunkach. |

## Wynik

`RemoveAxisDimensions` zwraca liczbę kandydatów (`int`) — liczoną tak samo
w dry-run i na żywo. Różnica tylko w tym, czy `Delete()` i `CommitChanges()` się wykonują.
