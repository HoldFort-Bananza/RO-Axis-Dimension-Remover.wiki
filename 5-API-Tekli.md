# 5. Fakty o API Tekli

Specyficzne dla wymiarów rysunkowych i profilu RO w tym projekcie —
uzupełnienie do ogólnych pułapek Tekla Open API współnych dla wszystkich
projektów w tym katalogu (jednostki, `TSAppConfigPatcherTask`,
`TransactionManager`, `SetActiveDrawing`, ramki rysunku, `GetAdvancedOption`
— te są udokumentowane w nadrzędnym `CLAUDE.md` obok kodu, nie tutaj).

## `Dimension.Value` to kolekcja, nie liczba

Trzeba iterować i szukać pierwszego elementu z właściwością `Value`
dającą się sparsować jako liczba (obsługa mieszanego formatowania tekstu
wymiaru). Zmierzone na żywym rysunku przez zrzut refleksją.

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

Jeśli żaden element kolekcji nie da się sparsować, funkcja zwraca `null` i
wywołujący kod **pomija ten wymiar** zamiast zgadywać — patrz
`RemoveRedundantAxisDimensions`, komunikat "UWAGA: wymiar dotyka osi, ale
nie udało się odczytać wyświetlanej wartości".

## `Dimension.Value` to rzut, nie odległość euklidesowa

Wyświetlana wartość to RZUT rozpiętości `StartPoint`→`EndPoint` na kierunek
pomiaru wymiaru — nie sama odległość 3D między tymi punktami. Dwa wymiary
mogą mieć identyczną rozpiętość `StartPoint`↔`EndPoint`, a różną wyświetlaną
wartość (bo mierzą pod różnym kątem), albo — jak w
[PUŁAPKA 5](4-Pulapka-5) — identyczną wyświetlaną wartość mimo mierzenia w
zupełnie różnych, prostopadłych kierunkach. **"Krótszy"/"większy" zawsze
znaczy po `Value`, nigdy po surowej geometrii.**

## Dla rury okrągłej lokalny punkt referencyjny (X=0) leży DOKŁADNIE na osi

To NIE jest awaria ani niejednoznaczność API — to definicja układu
współrzędnych profilu. Każdy wymiar odnoszący się do tego punktu (typowo:
wymiar całkowitej długości profilu) będzie "dotykał osi" wg prostego testu
współrzędnych (patrz `TouchesAxis` w
[Reguła i algorytm](2-Regula-i-Algorytm)), mimo że jest całkowicie poprawny
i nie ma nic wspólnego z niejednoznacznością oś/powierzchnia przy skosie.
To źródło błędu v3/v4-próba-1 — patrz [Historia wersji](3-Historia-Wersji).

## `StraightDimension.StartPoint`/`EndPoint` są w jednostkach modelu

Nie mm na papierze — zgodne z ogólną pułapką jednostek (nadrzędny
`CLAUDE.md`), ale warto pamiętać przy debugowaniu tego konkretnego serwisu,
bo `Value` (mm na papierze) i współrzędne (mm modelu) żyją w tym samym
wywołaniu obok siebie i łatwo je pomylić przy czytaniu logu `[diag]`.

## `StraightDimensionSet` — ryzyko kaskadowego usunięcia

Tekla grupuje pojedyncze `StraightDimension` w `StraightDimensionSet`
("łańcuch" — wspólna linia wymiarowa z wieloma odcinkami).
`sd.GetDimensionSet()` mówi, do jakiego zestawu należy dany wymiar. Jeśli
kandydat do usunięcia jest w TYM SAMYM zestawie co wymiar, który ma zostać,
`.Delete()` na jednym elemencie może teoretycznie kaskadowo ruszyć resztę
zestawu w Tekli, mimo że kod prosi o usunięcie tylko jednego konkretnego
obiektu.

`DescribeDimensionSet` (w `RoAxisDimensionService.cs`) czyta tę informację
do logu `[diag]` — **czysto do odczytu, nie wywołuje niczego, co modyfikuje
rysunek**:

```csharp
private static string DescribeDimensionSet(StraightDimension sd)
{
    try
    {
        var set = sd.GetDimensionSet();
        if (set == null) return "DimensionSet=brak (samodzielny wymiar)";
        int count = 0;
        var members = set.GetObjects();
        while (members.MoveNext()) count++;
        return $"DimensionSet={set.GetType().Name} elementów={count}";
    }
    catch (Exception ex)
    {
        return $"DimensionSet=błąd odczytu ({ex.GetType().Name}: {ex.Message})";
    }
}
```

Dodane specyficznie do diagnozy [PUŁAPKA 5](4-Pulapka-5), na wypadek gdyby
kaskadowe usunięcie tłumaczyło zgłoszenie operatora "usuwa jeden poziomy,
jeden pionowy" — na razie nie jest to potwierdzona przyczyna (najbardziej
prawdopodobne wyjaśnienie to błąd w samej regule wykrywania, nie efekt
uboczny `Delete()`), ale log zostaje jako dodatkowy sygnał przy dalszej
diagnozie.

## `UpDirection` — niedokończony trop

Refleksja nad `Tekla.Structures.Drawing.dll` wskazała na istnienie
właściwości `UpDirection`, prawdopodobnie związanej z orientacją/kierunkiem
pomiaru wymiaru. **Dokładny typ i miejsce w hierarchii klas (czy to na
`DimensionBase`, na atrybutach wymiaru, czy gdzie indziej) nie zostały
jeszcze ustalone** — to pierwszy krok naprawy [PUŁAPKA 5](4-Pulapka-5), nie
gotowy fakt do wykorzystania.
