# 5. Fakty o API Tekli

Specyficzne dla wymiarów rysunkowych, widoków, brył i profilu RO — zmierzone
w tym projekcie. Ogólne pułapki Tekla Open API (jednostki,
`TSAppConfigPatcherTask`, `TransactionManager`, `SetActiveDrawing`, ramka
rysunku, `GetAdvancedOption`) są w nadrzędnym `AGENTS.md` obok kodu.

## Wymiary

### `Dimension.Value` to kolekcja, nie liczba

Trzeba iterować i szukać pierwszego elementu z właściwością `Value` dającą
się sparsować jako liczba (mieszane formatowanie tekstu wymiaru). Zmierzone
zrzutem refleksją.

```csharp
private static double? GetDisplayedValue(StraightDimension sd)
{
    if (!(sd.Value is IEnumerable en)) return null;
    foreach (var item in en)
    {
        if (item == null) continue;
        var prop = item.GetType().GetProperty("Value");
        if (prop == null) continue;
        var raw = prop.GetValue(item);
        if (raw != null && double.TryParse(raw.ToString(), out double d)) return d;
    }
    return null;
}
```

### Wyświetlana wartość to rzut, nie odległość

`StraightDimension` pokazuje RZUT rozpiętości `StartPoint`→`EndPoint` na
kierunek prostopadły do `UpDirection`, nie odległość euklidesową.
„Krótszy”/„większy” zawsze po wyświetlanej wartości, nigdy po surowej
geometrii. Przy wstawianiu to się zemściło dwa razy: wymiar ukośnej cięciwy z
cudzym `UpDirection` pokazał `42` zamiast `59,96`, a wymiar z kierunkiem
liczonym z samej cięciwy wyszedł po skosie (w tym biurze wymiar jest zawsze
równoległy albo prostopadły do części). Rozwiązanie w
[Wymiar wcięcia](9-Wymiar-Wciecia).

### `StartPoint`/`EndPoint` — mm modelu w LOKALNYM układzie widoku

Nie mm na papierze i nie globalne współrzędne modelu. Punkty bryły
(`Solid`/`Face`/`Loop`) SĄ w globalnych współrzędnych (duże liczby, np.
`-164387,4`). Przejście: `View.DisplayCoordinateSystem` (niżej).

### `StraightDimensionSet` — kaskadowe usunięcie POTWIERDZONE na żywo

Tekla grupuje wymiary w łańcuchy (`sd.GetDimensionSet()`). Skasowanie wymiaru
do osi zabrało na żywym rysunku wcześniej wstawiony wymiar długości wcięcia w
tym samym widoku, choć kod o to nie prosił. Stąd `InsertMissing` nie zależy
od istnienia wymiaru do osi — po prostu uzupełnia brak. `DescribeDimensionSet`
loguje przynależność kandydata (tylko odczyt).

### `Insert()` + `CommitChanges()` = `true` nie znaczy, że wymiar istnieje

Zmierzone: oba zwróciły `true`, a niezależny odczyt w osobnym procesie nie
znalazł wymiaru. Kod po insercie czyta widok ponownie i dopiero wtedy loguje
sukces. Ponadto reużycie tego samego uchwytu `Drawing` po `CommitChanges()`
dawało błędne `drawing.Mark` — między operacjami odświeżać przez
`GetActiveDrawing()`.

### `Modify()` po przesunięciu punktu wymiaru nic nie zmienia

Zmierzone 2026-09-29: `StartPoint`/`EndPoint` ustawione na nowy punkt,
`Modify()` i `CommitChanges()` zwróciły `true`, ponowny odczyt **w tym samym
procesie** pokazał nowy punkt — a niezależny odczyt w osobnym procesie stary.
Zmiana punktów = nowy `Insert()` + `Delete()` starego. **Odczyt w tym samym
procesie nie jest dowodem** — nową operację zapisu weryfikować osobnym
procesem (`--diag-dimension-style`).

### `Placing=Free` — Tekla sama przestawia wstawiony wymiar

Zmierzone 2026-10-02 (odczyt z osobnego procesu): wymiar wstawiony z
rozmieszczeniem swobodnym (`DimensionSetBaseAttributes.Placing.Placing =
Placings.Free`, tak mają też wszystkie wymiary Tekli na rysunkach) Tekla
przesuwa po wstawieniu — na siatkę co 5 mm papieru i z dala od kolizji
(kazane 200 mm od osi → 150 i 250). `Distance` przy `Free` to tylko punkt
startowy.

- `Placings.Fixed` w atrybutach przekazanych do konstruktora
  `StraightDimension` **jest ignorowane** — po wstawieniu dalej `Free`.
- Działa: po `Insert()` ustawić na zestawie (`GetDimensionSet()` jako
  `StraightDimensionSet`) `Attributes.Placing.Placing = Fixed` i
  `Distance`, potem `Modify()` + `CommitChanges()`.
- `StraightDimension.Distance` jest tylko do odczytu; `StraightDimensionSet.Distance` da się ustawić.
- **Tekla zapisuje końce wymiaru we własnej kolejności** i od swojego
  `StartPoint` liczy `Distance`. Odległość trzeba więc liczyć od wymiaru
  odczytanego po wstawieniu, nie od punktu podanego w konstruktorze.
- **Styl odczytany z istniejącego wymiaru nie przenosi się na nowy**
  (zmierzone 2026-10-02 na `[35270]`, odczyt z osobnego procesu). Wzorzec
  `Arial Narrow 2,50`, min. odstęp 5 → wstawiony `Arial 3,50`, min. 8 —
  zarówno z atrybutami wzorca w konstruktorze, jak i z czcionką ustawioną
  potem przez `Modify()` zestawu (też nowym obiektem `FontAttributes`,
  osobnym `Modify()`, także z nazwą `Arial`; `Fixed` w tym samym
  `Modify()` się przyjmuje). Działa styl z pliku atrybutów:
  `new StraightDimensionSet.StraightDimensionSetAttributes("#HFT_Dim_W_Standard")`
  — wynik `Arial Narrow 2,50`, min. 5, jak wymiary Tekli. Ten plik w
  `attributes` modelu wskazują firmowe `W_View_Dim_*` (rysunki pojedynczej
  części); `A_View_Dim_*` (zespoły) mają `#HFT_Dim_Standard` 3,50, a Tekli
  `standard.dim` to Arial 3,50. Od PR #76 oba wstawienia (wymiar wcięcia,
  rozciągnięta średnica) biorą styl z tego pliku.

### Łańcuch wymiarów nie zawsze kasuje się kaskadowo

Na innym rysunku skasowanie jednego elementu `StraightDimensionSet` zabrało
sąsiedni wymiar; 2026-09-29 skasowanie 7 wymiarów z łańcuchów 2–4 elementów
zostawiło pozostałe elementy nietknięte (łańcuchy malały 4→3→2). Mechanizm
kaskady nieustalony — po kasowaniu zawsze patrzeć, co zostało.

### `SetActiveDrawing` na już otwartym rysunku go przeładowuje

I gubi niezapisane zmiany (zmierzone 2026-09-29: diagnostyka po Mark cofnęła
7 skasowanych chwilę wcześniej wymiarów). `DiagRunner.OpenUnlessActive`
bierze otwarty rysunek o tym samym Mark tak, jak jest.

## Profil RO

### Lokalny punkt referencyjny (X=0) leży DOKŁADNIE na osi rury

Definicja układu profilu, nie awaria. Każdy wymiar od tego punktu (całkowita
długość, promień) „dotyka osi” w prostym teście współrzędnych — źródło
większości błędów reguły (v3, v4-próba-1, PUŁAPKA 6).

### Profil: `Profile.ProfileString` zaczyna się na `"RO"`

Np. `"RO42.4*3.2"`. Rysunkowy `Part` nie ma profilu — przez
`Model.SelectModelObject(part.ModelIdentifier)`.

## Bryła

- **`Face`/`Loop`/`FaceEnumerator`/`LoopEnumerator` są w namespace
  `Tekla.Structures.Solid`** (assembly `Tekla.Structures`), nie w
  `Tekla.Structures.Model`, mimo że `GetFaceEnumerator()` jest na
  `Model.Solid`.
- **Rura jest pusta w środku → ściana cięcia to pierścień z DWIEMA pętlami.**
  Nie zlewać wierzchołków obu pętli — zewnętrzna to ta o większym rozstawie
  własnych wierzchołków. Zlanie dawało bezsensowne dystanse.
- Krótki kawałek rury przycięty na obu końcach ma ~26 ścian: 24 segmenty
  ścianki walca, proste przycięcie (normalna dokładnie osiowa) i ściana cięcia
  złącza (normalna zgodna z kątem z adnotacji rysunku, np. `19,9°`).

## Widoki

- **`CoordinateSystem` nie ma metody transformacji.** `View.DisplayCoordinateSystem`
  służy do przeliczenia punktów modelu na widok, ale trzeba liczyć ręcznie:
  `p - Origin`, potem iloczyny skalarne z `AxisX`, `AxisY`,
  `AxisX.Cross(AxisY)`. Dla kierunku (wektora) bez odejmowania `Origin`.
- **Jeden widok może pokazywać OBA końce złącza** — lokalna oś X biegnie
  wzdłuż całej belki. Ograniczenie wyszukiwania „do widoku wymiaru” nie usuwa
  dwuznaczności.
- **`View.Name` bywa puste** — widoki porównywać po `View.Origin` z tolerancją.
- **`View.Width`/`Height` = bounding box zawartości.** Ramka widoku rośnie z
  zawartością, więc nie da się z niej sprawdzić, czy nowy wymiar wyjdzie poza
  arkusz. Wektory `View`/`DisplayCoordinateSystem` są znormalizowane (długość
  1,0) — nie niosą skali; `View` nie ma właściwości skali. Temat porzucony.
- **`ViewBase.GetAllObjects()` działa na `ViewBase`** — `DetailView`/
  `SectionView` nie są `View`; rzutować w dół tylko gdy trzeba (np. `.Name`).
- **Typ rysunku:** `SinglePartDrawing` (rysunek „Einzelteil”) vs
  `AssemblyDrawing` (zespół) — zwykłe `is`.

## `Picker`

- **`Picker.PickPoint` potrafi zawiesić proces w nieskończoność** przy kliku
  w miejsce widoku bez geometrii w tolerancji (dla rur bez kreskowania spora
  część widoku jest „martwa”). Zmierzone dwukrotnie. Jedyne wyjście: Esc w
  Tekli → `PickerInterruptedException`. Wymuszanie fokusu na Tekli przed
  pickerem pogłębiało problem.
- `Picker` ma prywatny konstruktor — instancja tylko przez
  `DrawingHandler.GetPicker()`.
- `Picker.PickerTypes`: `OnePoint`, `TwoPoints`, `ThreePoints`, `NPoints`,
  `Points`, `OneObject`, `NObjects` — brak trybu „zaznacz obszarem”.
