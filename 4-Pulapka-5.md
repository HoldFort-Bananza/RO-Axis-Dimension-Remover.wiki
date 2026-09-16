# 4. PUŁAPKA 5 — otwarty błąd, zdiagnozowany, do naprawy

**To jest jedyny priorytet tego projektu.** Tracked też jako
[issue #18](https://github.com/HoldFort-Bananza/RO-Axis-Dimension-Remover/issues/18)
na GitHubie — zostaw tam komentarz z postępem, jeśli coś ustalisz.

## Stan bezpieczeństwa

**`dryRun: true` w `MainForm.cs` — BRAMA ZAMKNIĘTA.** Przycisk nic nie
kasuje, tylko loguje. Tak ma zostać, dopóki ten błąd nie zostanie naprawiony
i [brama bezpieczeństwa](8-Brama-Bezpieczenstwa) nie przejdzie od zera dla
nowej reguły.

## Na czym polega błąd

Zdiagnozowane z logu `[diag]` i zgłoszenia operatora: **"usuwa jeden
poziomy, jeden pionowy"**. Operator miał rację od pierwszego zgłoszenia —
to NIE był pojedynczy incydent ani błędna interpretacja.

Para wymiarów `21`/`21` na jednym z rysunków testowych (patrz
[Historia wersji](3-Historia-Wersji), "Rysunek B") to **NIE duplikat**. To
DWA PROSTOPADŁE wymiary tego samego skosu 45° — jeden mierzy offset
**poziomo** (wzdłuż rury), drugi **pionowo** (w poprzek). Oba pokazują `21`
tylko dlatego, że kąt skosu to dokładnie 45° (adnotacja `45°` jest na
rysunku). Równa wartość, zupełnie inne znaczenie.

Reguła v4 (patrz [Reguła i algorytm](2-Regula-i-Algorytm), krok 4) widzi:
oba dotykają osi ✓, oba krótkie ✓, oba blisko siebie ✓, oba `21,0` ✓ →
"duplikat, kasuj jeden" → **ginie CAŁA jedna informacja** (albo poziom, albo
pion). To dokładnie to, co operator opisał od początku jako "usuwa całą
szerokość albo całą długość".

### Dane z logu `[diag]`

```
21,0  Start=(5775,0; 0,0;  0,0)   End=(5796,2; 21,2; 0,0)
21,0  Start=(5775,0; 0,0; 21,2)   End=(5796,2; 21,2; 0,0)
```

Zwróć uwagę: oba wymiary mają **ten sam `EndPoint`** (5796,2; 21,2; 0,0), a
`StartPoint` różni się dokładnie w tej współrzędnej, którą każdy z nich
mierzy — jeden w Y, drugi w Z. To geometryczny podpis dwóch prostopadłych
pomiarów tego samego naroża, nie duplikatu.

## Dlaczego wyświetlana wartość nie wystarcza do rozróżnienia

Wyświetlana wartość (`Dimension.Value`) to RZUT rozpiętości
`StartPoint`→`EndPoint` na kierunek pomiaru wymiaru, nie surowa odległość
euklidesowa (patrz [Fakty o API Tekli](5-API-Tekli)). Dla obu wymiarów
powyżej, rzut na `(1,0,0)` i rzut na `(0,1,0)` dają **to samo** 21,2 — sama
rozpiętość nie rozróżnia tych dwóch przypadków. Trzeba dodatkowej informacji
o **kierunku pomiaru**.

## Kierunek naprawy (NIE zaimplementowane)

Porównywać KIERUNEK POMIARU wymiaru, nie tylko wartość — **dwa prostopadłe
wymiary nigdy nie są duplikatem, nawet przy identycznej wartości.**

Trop z refleksji nad `Tekla.Structures.Drawing.dll`: **istnieje
`UpDirection`** — prawdopodobnie na typie atrybutów wymiaru albo w
hierarchii `DimensionBase`, ale dokładny typ/lokalizacja **nie zostały
jeszcze ustalone**. To pierwszy krok naprawy.

## Musi dalej działać: Rysunek A (24/12)

Para `24`/`12` na Rysunku A (patrz [Historia wersji](3-Historia-Wersji)) to
RÓWNOLEGŁE wymiary o RÓŻNYCH wartościach (są DWA wymiary `24`, a `12` jest
faktycznie zbędny) — prawdziwy duplikat, operator potwierdził wizualnie i
osobno w nadzorowanym teście. **Fix nie może zepsuć tego przypadku.**

| Rysunek | Para | Relacja geometryczna | Ma być kasowana? |
|---|---|---|---|
| A | `24` / `12` | Równoległe, różne wartości | TAK — `12` to duplikat |
| B | `21` / `21` | Prostopadłe, ta sama wartość (przypadkiem, kąt 45°) | NIE — dwa różne pomiary |

## Dlaczego trzy "czyste" testy tego nie złapały

Zobacz [Historia wersji](3-Historia-Wersji), sekcja "Dlaczego trzy czyste
testy tego nie złapały" — to najważniejsza lekcja z całego projektu i
dotyczy WSZYSTKICH przyszłych zmian reguły, nie tylko tej.

## Konkretne kroki naprawy, w tej kolejności

1. **Dokończyć refleksję nad `Tekla.Structures.Drawing.dll`**: gdzie
   dokładnie siedzi `UpDirection` (typ, klasa nadrzędna) i co jeszcze opisuje
   orientację/kierunek pomiaru `StraightDimension`.
2. **Dopisać te pola do logu `[diag]`** w `RoAxisDimensionService.cs` (obok
   `DescribeDimensionSet`) i zebrać dane z OBU rysunków testowych przez
   `RoAxisDimensionRemover.exe --diag-mark "[Mark]"`. Nic nie kasuje, w
   pełni bezpieczne niezależnie od stanu `dryRun` — patrz
   [Diagnostyka](6-Diagnostyka).
3. **Dopiero na tych ZMIERZONYCH danych zaprojektować regułę**: prostopadłe
   wymiary nigdy nie są duplikatem, nawet przy identycznej wartości.
   Sprawdzić, że Rysunek A (`24`/`12`, różne wartości) to para RÓWNOLEGŁA
   (ma dalej być kasowana), a Rysunek B (`21`/`21`, ta sama wartość) to para
   PROSTOPADŁA (nie ruszać).
4. **Brama od zera, dla TEJ konkretnej zmiany reguły**: dry-run na obu
   rysunkach → operator patrzy na żywy rysunek w Tekli w momencie kliknięcia
   → pytanie do operatora zadane BEZ podpowiadania odpowiedzi ("czy rysunek
   nadal opisuje wszystko, co musi opisywać?", NIE "czy to poprawnie usunęło
   duplikat?") → dopiero wtedy `dryRun: false`. **Nie licz potwierdzeń z
   poprzedniej (błędnej) bramy v4 — ta reguła jest inna i wymaga własnego,
   pełnego przejścia.** Pełna procedura:
   [Brama bezpieczeństwa](8-Brama-Bezpieczenstwa).
