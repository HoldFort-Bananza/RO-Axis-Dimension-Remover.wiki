# 2. Reguła i algorytm (v4)

> 🛑 **STRONA NIEAKTUALNA (stan na 2026-09-29).** Opisuje regułę v4, która
> już nie istnieje w kodzie. Aktualnie (v0.3.1): reguła v6 kasuje KAŻDY
> wymiar dotykający osi z realną głębią Z w wybranym widoku, tylko na
> rysunkach `SinglePartDrawing` i tylko w widokach z częścią o profilu RO;
> brakujący wymiar wcięcia wstawia `NotchPilot.InsertMissing`. Pełny,
> aktualny opis: `AGENTS.md` w repozytorium kodu.

Cała logika jest w jednej metodzie:
`RoAxisDimensionService.RemoveRedundantAxisDimensions`. Pięć kroków, każdy
ze stałą, która ma udokumentowane pochodzenie (pomiar, nie wyczucie).

> ⚠️ **v4 przeszło bramę bezpieczeństwa i mimo to okazało się mieć poważny
> błąd — patrz [PUŁAPKA 5](4-Pulapka-5).** Ten opis dokumentuje, co reguła
> RÓB, nie że jest poprawna.

## Krok 1 — `TouchesAxis`: czy wymiar w ogóle dotyka osi

```csharp
private static bool TouchesAxis(StraightDimension sd)
{
    bool yDiffers = Math.Abs(sd.StartPoint.Y - sd.EndPoint.Y) > CoordDiffersToleranceMm;
    bool zDiffers = Math.Abs(sd.StartPoint.Z - sd.EndPoint.Z) > CoordDiffersToleranceMm;

    if (yDiffers && (NearZero(sd.StartPoint.Y) || NearZero(sd.EndPoint.Y))) return true;
    if (zDiffers && (NearZero(sd.StartPoint.Z) || NearZero(sd.EndPoint.Z))) return true;
    return false;
}
```

Sprawdzana jest **tylko** współrzędna, która się RÓŻNI między `StartPoint` i
`EndPoint` (Y albo Z) — nie obie na sztywno. Inaczej wymiar leżący płasko w
widoku (dla którego jedna współrzędna jest 0 dla OBU końców, bo widok jest
2D, nie dlatego że to oś) fałszywie łapałby się jako "na osi". To dokładnie
błąd v1 — patrz [Historia wersji](3-Historia-Wersji).

Stałe:

| Stała | Wartość | Pochodzenie |
|---|---|---|
| `AxisToleranceMm` | 0.5 mm | mm na papierze. Promień profilu RO nigdy nie schodzi blisko zera, więc ten margines bezpiecznie odróżnia "dokładnie na osi" od "na powierzchni" nawet dla najcieńszych rur. |
| `CoordDiffersToleranceMm` | 0.01 mm | Próg, powyżej którego współrzędna MIĘDZY końcami uznajemy za "różną". |

## Krok 2 — filtr długości własnej (dodany w v4)

```csharp
double ownLength = PointDistance(sd.StartPoint, sd.EndPoint);
if (ownLength > SameJointDistanceMm) { /* pomiń jako kandydata */ }
```

Wymiar dotykający osi, ale dłuższy niż `SameJointDistanceMm` między własnym
`StartPoint` a `EndPoint`, jest wykluczany z kandydatów — dwuznaczność
oś/powierzchnia dotyczy z definicji tylko krótkiego, lokalnego wymiaru przy
złączu, nie całkowitej długości profilu (której lokalny punkt startowy leży
na osi z definicji układu współrzędnych rury, nie przez przypadek). Bez tego
filtra wymiar całkowitej długości myli się z prawdziwymi kandydatami do
kasowania — dokładnie błąd v3, zdiagnozowany dopiero w v4.

## Krok 3 — `GroupByProximity`: grupowanie po złączu, nie po widoku

Single-linkage clustering: dwa wymiary trafiają do tej samej grupy, jeśli
KTÓRYKOLWIEK z ich punktów końcowych leży bliżej niż `SameJointDistanceMm`
od punktu drugiego wymiaru (`MinPointDistance` sprawdza wszystkie 4
kombinacje Start/End).

Grupowanie po **bliskości geometrycznej**, nie po przynależności do widoku —
jeden widok może zawierać kilka niepowiązanych złączy RO. Grupowanie po
całym widoku było błędem v2.

| Stała | Wartość | Pochodzenie |
|---|---|---|
| `SameJointDistanceMm` | 300 mm | Jednostki modelu (mm), NIE mm na papierze. Szacunek: dwa punkty tego samego złącza RO leżą w odległości rzędu promienia profilu (dziesiątki mm), a osobne złącza na jednym rysunku balustrady dzieli zwykle metr i więcej. 300 mm to margines bezpieczeństwa między tymi skalami — **do zweryfikowania na kolejnych rysunkach z wieloma złączami w jednym widoku.** |

## Krok 4 — w każdym klastrze zostaje największa wartość

```csharp
var keep = cluster.OrderByDescending(c => c.Value).First();
```

Porównanie jest po **wyświetlanej wartości** (`Dimension.Value`, przez
`GetDisplayedValue`), NIE po surowym geometrycznym dystansie
`StartPoint`↔`EndPoint`. Te dwie liczby to różne rzeczy — `Value` to rzut
rozpiętości na kierunek pomiaru wymiaru, nie odległość euklidesowa. Patrz
[Fakty o API Tekli](5-API-Tekli).

**To właśnie ten krok ma błąd opisany w [PUŁAPKA 5](4-Pulapka-5):** "ta sama
wartość + bliskość geometryczna" nie implikuje duplikatu, jeśli oba wymiary
mierzą w PROSTOPADŁYCH kierunkach.

## Krok 5 — klaster z jednym kandydatem nie jest ruszany

```csharp
if (cluster.Count < 2) { continue; } // pojedyncze złącze - nie duplikat
```

To jedyny sposób opisania danego miejsca — nie duplikat.

## Diagram decyzji (za widok)

```
dla każdego StraightDimension w widoku:
    TouchesAxis? ──nie──▶ pomiń (zwykły wymiar do powierzchni)
       │tak
       ▼
    własna długość > 300mm? ──tak──▶ pomiń (to wymiar całkowitej długości)
       │nie
       ▼
    dodaj do kandydatów

kandydatów < 2? ──tak──▶ koniec dla tego widoku (nic do zrobienia)
   │nie
   ▼
GroupByProximity (próg 300mm, single-linkage)

dla każdego klastra:
    rozmiar < 2? ──tak──▶ pomiń (jedyny wymiar do tego złącza)
       │nie
       ▼
    zostaw wymiar o największej Value, skasuj resztę   ← BŁĄD: nie sprawdza kierunku pomiaru
```
