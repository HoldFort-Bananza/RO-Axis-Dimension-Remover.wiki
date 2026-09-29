# 3. Historia wersji

> ⚠️ **Przeczytaj to przed zmianą reguły detekcji.** Dwie z tych wersji
> NAPRAWDĘ skasowały dobre wymiary na żywym modelu, zanim ktoś to zauważył.
> Bez tej listy łatwo powtórzyć te same błędy pod inną postacią.

Dwa rysunki testowe (identyfikowane tu opisowo, nie po numerze — patrz
`README.md` w repo kodu dla wyjaśnienia konwencji):

- **Rysunek A** — profil RO, jedno złącze w widoku. Prawdziwa para
  duplikat/oryginał: `24`/`12` (RÓŻNE wartości, są DWA wymiary `24`).
- **Rysunek B** — profil RO, więcej złączy w jednym widoku ogólnym.
  Zawiera parę `21`/`21` (TA SAMA wartość) — patrz [PUŁAPKA 5](4-Pulapka-5).

## v1 — fałszywe trafienie na współrzędnej

**Błąd:** `TouchesAxis` sprawdzał WSZYSTKIE współrzędne, nie tylko tę
różniącą się między końcami — złapał prawidłowy wymiar "z boku rury" (dla
którego jedna współrzędna jest 0 dla obu końców, bo widok jest 2D) jako
fałszywy duplikat.

**Skutek: skasował dobry wymiar na żywym modelu (Rysunek A).**

**Poprawka:** sprawdzać tylko współrzędną, która RÓŻNI SIĘ między
`StartPoint` i `EndPoint` tego samego wymiaru. Patrz `TouchesAxis` w
[Reguła i algorytm](2-Regula-i-Algorytm).

## v2 — grupowanie po całym widoku

Po poprawce v1 program grupował wszystkie wymiary "dotykające osi" w CAŁYM
widoku i zostawiał tylko jeden (o największej wyświetlanej wartości),
kasując resztę. Zadziałało poprawnie na Rysunku A (jeden widok = jedno
złącze).

**Błąd: na Rysunku B (więcej złączy RO w jednym widoku ogólnym) skasowało
WSZYSTKIE wymiary do osi w widoku**, łącznie z takimi należącymi do
zupełnie innych, niepowiązanych złączy.

**Poprawka:** `GroupByProximity` — grupować po bliskości geometrycznej
(single-linkage, próg `SameJointDistanceMm = 300 mm`), nie po przynależności
do widoku.

## v3 — grupowanie po bliskości nadal kasowało za dużo

Po wdrożeniu grupowania po bliskości, Rysunek B nadal tracił WSZYSTKIE
wymiary do osi w teście operatora. **Przyczyna nieznana na koniec tamtej
sesji** — zdiagnozowana dopiero w v4, przez odczyt logu `[diag]`, nie przez
zgadywanie.

## v4, próba 1 (ODRZUCONA) — wymóg identycznej wartości

**Diagnoza v3:** klaster bliskości na Rysunku B mieszał 2 prawdziwe
duplikaty (21 mm) z wymiarem całkowitej długości profilu (5796 mm), który
też "dotyka osi" (bo lokalny początek układu współrzędnych rury leży na
osi z definicji — patrz [Fakty o API Tekli](5-API-Tekli)). Reguła "zostaw
największy" zostawiała 5796 mm (przypadkiem poprawnie), ale kasowała OBA
wymiary 21 mm.

**Pierwsza próba poprawki:** kasować w klastrze tylko wymiary o IDENTYCZNEJ
wartości. Działało na Rysunku B, ale **zepsuło Rysunek A** — tam prawdziwa
para duplikat/oryginał to 24 mm i 12 mm (RÓŻNE wartości, bo jeden koniec
dotyka powierzchni a drugi osi, więc rzut wychodzi inny) — wymóg równości
wartości nie kasował niczego.

**Wniosek: odrzucone.** "Różne wartości" samo w sobie NIC nie mówi o tym,
czy dwa wymiary są duplikatem — potrzebne było inne kryterium.

## v4 — filtr długości własnej

**Poprawka, która zadziałała na obu rysunkach w testach dry-run:**
dwuznaczność oś/powierzchnia dotyczy z definicji tylko KRÓTKIEGO, lokalnego
wymiaru przy złączu — wymiar całkowitej długości profilu nie ma tego
problemu. Odfiltrowuje się więc z kandydatów każdy wymiar "dotykający osi",
którego WŁASNA długość (`StartPoint`–`EndPoint`) przekracza
`SameJointDistanceMm` (300 mm — ten sam próg co przy grupowaniu, sensownie:
"lokalne złącze" ma skalę promienia profilu, nie metrów). Reguła "zostaw
największą wartość w klastrze" wraca bez zmian — **ona była poprawna**,
brakowało tylko wykluczenia wymiaru, który w ogóle nie powinien być
kandydatem.

**Zweryfikowane w dry-run po zmianie:**
- Rysunek A: kasuje dokładnie `12 mm`, zostawia `24 mm` i `2811 mm`
  (`2811 mm` jawnie odfiltrowany jako "nie lokalny artefakt złącza").
- Rysunek B: 2 widoki, każdy z klastrem 2 prawdziwych duplikatów po 21 mm —
  kasuje po jednym w każdym, `5796 mm` (całkowita długość) jawnie
  odfiltrowany i nietknięty w obu widokach.

**Potwierdzone wizualnie przez operatora w Tekli** — na obu rysunkach,
patrząc na rzeczywisty rysunek (nie tylko dry-run + log). `dryRun` w
`MainForm.cs` przełączony na `false` tego samego dnia.

### ⚠️ To potwierdzenie okazało się niewystarczające

Potwierdzało tylko, że "usuwa jeden z pary o tej samej wartości" — nie
sprawdzało, czy para na Rysunku B jest w ogóle duplikatem. **Nie jest:** to
dwa PROSTOPADŁE wymiary tego samego skosu 45°, nie duplikat. Pełna diagnoza:
[PUŁAPKA 5](4-Pulapka-5).

## Dlaczego trzy "czyste" testy tego nie złapały

**Najważniejsza lekcja z całego projektu.** Testy sprawdzały, czy realne
kasowanie zgadza się z PRZEWIDYWANIEM DRY-RUN, a nie czy wynik jest
POPRAWNY INŻYNIERSKO. To tautologia — dry-run i realny przebieg używają
tego samego kodu, więc zawsze się zgodzą, także gdy oba są błędne. Do tego
pytanie do operatora było zadane z już wbudowanym założeniem ("usuwa jeden
z pary duplikatów — poprawnie?"), więc potwierdzenie dotyczyło ramki
pytania, nie geometrii rysunku.

**Nigdy nie waliduj reguły przez porównanie z jej własnym dry-runem.**
Waliduj przez pytanie "czy po tej operacji rysunek nadal opisuje wszystko,
co musi opisywać?" — i formułuj pytanie do operatora BEZ podpowiadania
odpowiedzi. Zobacz [Brama bezpieczeństwa](8-Brama-Bezpieczenstwa) po pełną
procedurę, która z tej lekcji wynika.

## PUŁAPKA 2 (osobna, nie wersja) — "krótszy" nie znaczy mniejszy dystans

"Krótszy" nie znaczy mniejszy surowy dystans 3D między
`StartPoint`/`EndPoint` — to osobna liczba od wyświetlanej wartości
(`Dimension.Value` to rzut na kierunek wymiaru, nie odległość euklidesowa).
Trzeba porównywać wyświetlaną wartość, nie geometrię. Patrz
[Fakty o API Tekli](5-API-Tekli).

## Wydania po v0.2.4 (skrót — szczegóły w `AGENTS.md` repozytorium kodu)

| Wydanie | Data | Zmiana |
|---|---|---|
| v0.3.0 | 2026-09-28 | Reguła v6 (wymóg realnej głębi Z — PUŁAPKA 6), wymiar wcięcia produkcyjny (`InsertMissing`), filtr kąta cięcia 10°, guard: kasowanie tylko w widokach z profilem RO. |
| v0.3.1 | 2026-09-29 | Guard `SinglePartDrawing` w kasowaniu i we wstawianiu wymiaru wcięcia. v0.3.0 potrafiła fałszywie kasować na rysunkach zespołów (14 fałszywych kandydatów na zespole balustrady ze śrubami i płytkami). Allowlista: inne typy rysunków (`CastUnitDrawing`, `GADrawing`, `MultiDrawing`) są blokowane, dopóki nie zostaną zmierzone. |
