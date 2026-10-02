# 3. Historia wersji

> ⚠️ **Przeczytaj to przed zmianą reguły detekcji.** Trzy z tych wersji
> (v1, v2, v5) NAPRAWDĘ skasowały dobre wymiary na żywym modelu, zanim ktoś
> to zauważył. Bez tej listy łatwo powtórzyć te same błędy pod inną postacią.

Rysunki testowe (identyfikowane tu opisowo, nie po numerze — patrz
`README.md` w repo kodu dla wyjaśnienia konwencji):

- **Rysunek A** — profil RO, jedno złącze w widoku. Prawdziwa para
  duplikat/oryginał: `24`/`12` (RÓŻNE wartości, są DWA wymiary `24`).
- **Rysunek B** — profil RO, więcej złączy w jednym widoku ogólnym.
  Zawiera parę `21`/`21` (TA SAMA wartość) — patrz [PUŁAPKA 5](4-Pulapka-5).
  Od 2026-09-25 zniknął z modelu (część usunięta), skan z 2026-09-29 znów
  go znalazł.
- **Rysunek C** — profil RO, jedna ściana cięcia pod ~19,9°. Na nim wyszła
  PUŁAPKA 6 i pierwszy realny insert wymiaru wcięcia.
- Dalsze rysunki (koniec prosty + koniec 45°, podwójny skos, rysunek zespołu
  balustrady, blacha) — opisane tam, gdzie się pojawiają.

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
para „promień (płaski) + artefakt skosu (z głębią Z)”, nie duplikat. Pełna
diagnoza: [PUŁAPKA 5](4-Pulapka-5) (mechanizm doprecyzowany przy PUŁAPCE 6,
niżej).

## v5 — kasuj wszystko, bez dedupu (2026-09-23)

**Zmiana podejścia, nie łatka:** zamiast decydować, który wymiar z pary jest
duplikatem, v5 kasuje KAŻDY wymiar dotykający osi w wybranym widoku.
Docelowo w to miejsce wchodzi [wymiar wcięcia](9-Wymiar-Wciecia), więc pytanie
„duplikat czy nie” znika. Grupowanie po bliskości usunięte z kodu. Przeszła
bramę: na Rysunku C dry-run znalazł `8 mm` i `21 mm`, operator zgodził się na
realne kasowanie.

## v5 → PUŁAPKA 6: promień rury kasowany

Zaraz po bramie operator zgłosił: program skasował `21 mm` — **wymiar
promienia rury, potrzebny na budowie** („skąd oni będą wiedzieć, jakiej
średnicy ma być rura”). To zwykły, płaski wymiar 2D, który tylko przypadkiem
ma `Y = 0` na jednym końcu (punkt referencyjny rury leży na osi).

```
"21 mm": Start=(0;-21,20;0) End=(7,68;0;0)      Z=0 na OBU końcach (płaski)
"8 mm":  Start=(0;-21,20;0) End=(7,68;0;21,20)  Z zmienia się 0 → 21,2
```

Na Rysunku B ten sam wzorzec powtarza się na obu końcach — para `21`/`21`
to nie „dwa prostopadłe pomiary skosu”, jak sądzono przy PUŁAPCE 5, tylko
promień + artefakt.

## v6 — wymóg realnej głębi Z (aktualna)

`TouchesAxis` wymaga najpierw, żeby `Z` różniło się między końcami wymiaru;
dopiero wtedy sprawdza zero. Płaskie wymiary są wykluczone od razu.
Brama przeszła drugi raz tego samego dnia: dry-run na obu końcach Rysunku B
dał po jednym kandydacie, `21 mm` zachowany, operator na pytanie „czy rysunek
nadal opisuje wszystko?” odpowiedział „tak”. Szczegóły:
[Reguła kasowania](2-Regula-i-Algorytm).

## Guardy zakresu (2026-09-25 i 2026-09-29)

- **Profil RO:** skan całego modelu pokazał setki trafień na blachach,
  dźwigarach, kątownikach — nic nie sprawdzało profilu. Na blasze z
  rozstawem otworów program „znalazł” 4 potrzebne wymiary. Guard
  `ViewHasRoProfile`: po nim ta sama blacha daje 0 kandydatów, Rysunek C
  dalej 1.
- **Rysunek pojedynczej części:** na rysunku zespołu balustrady (śruby M16,
  płytki) 14 kandydatów, wszystkie fałszywe (geometria detali śrubowych).
  Guard `SinglePartDrawing` — w kasowaniu i we wstawianiu.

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

## Wydania

| Wydanie | Data | Zmiana |
|---|---|---|
| v0.1.0 – v0.2.4 | wcześniej | Reguły v1–v4, `dryRun` przełączany w trakcie diagnozy PUŁAPKI 5 — patrz [Budowanie i wydawanie](7-Budowanie-i-Wydawanie) |
| v0.3.0 | 2026-09-28 | Reguła v6, wymiar wcięcia produkcyjny (`InsertMissing`), filtr kąta cięcia 10°, guard profilu RO |
| v0.3.1 | 2026-09-29 | Guard `SinglePartDrawing` w kasowaniu i we wstawianiu. v0.3.0 potrafiła fałszywie kasować na rysunkach zespołów. Allowlista: `CastUnitDrawing`, `GADrawing`, `MultiDrawing` blokowane, dopóki nie zostaną zmierzone. |
| v0.3.2 | 2026-09-29 | Rozciąganie promienia przy skosie do pełnej średnicy (potwierdzone na dwóch rysunkach), porównanie wymiarów także po kierunku pomiaru, diagnostyka po Mark nie przeładowuje otwartego rysunku. |
| v0.3.3 | 2026-09-29 | **Poprawka błędu v0.3.2**: rozciąganie łapało też wymiar całkowitej długości rury (od punktu na osi do czubka cięcia) i zamieniłoby go na 42 mm. Teraz promień musi mierzyć w poprzek rury, a jego koniec na osi leżeć w obrębie cięcia. Gdy w widoku nie ma wzorca stylu, brany jest z innego widoku. |
| v0.3.4 | 2026-09-29 | Gięte rury (łuki poręczy) pomijane przy kasowaniu i wstawianiu — v0.3.3 kasowała na łukach dobre wymiary. Diagnostyka widoku i kąta cięcia, refaktor bez zmiany reguł, poprawka nakładania się przycisków pod paskiem „nowsza wersja”. |
| v0.3.5 | 2026-09-30 | Próg kąta cięcia 10° → 6,5°: końce ścięte pod 8–9° dostają wymiar wcięcia (operator ocenił koniec 8,7° jako ścięty). Wcześniej „Usuń” kasował tam wymiary do osi bez zamiennika. |
| v0.3.6 | 2026-09-30 | **Poprawka błędu kasującego dane**: „Usuń” kasował całkowitą długość rur krótszych niż 300 mm — teraz wymiar do osi musi leżeć w obrębie ścięcia. Rozciąganie promienia łapie też promień idący do osi na drugim końcu rury. |
| v0.3.7 | 2026-09-30 | Log w oknie programu zostaje przez wszystkie operacje na jednym rysunku i czyści się dopiero przy innym. Reguły bez zmian. |
| v0.3.8 | 2026-10-01 | Szerokość wcięcia odsuwana od środka rury w stronę swojego końca — dwie szerokości nie lądują już jedna na drugiej. |
| v0.3.9 | 2026-10-01 | Shift + klik na „Usuń” czyści wymiary do osi we wszystkich widokach rysunku. Reguły bez zmian. |
| v0.3.10 | 2026-10-01 | Długość wcięcia odsuwana od sąsiedniego widoku — w dolnym z dwóch widoków nie wchodzi już w ramkę górnego. |
| v0.3.11 | 2026-10-02 | Wstawione wymiary wcięcia stoją na rzędach wymiarów Tekli (zajęty rząd → następny) i są przypięte (rozmieszczenie stałe), więc Tekla już ich nie przestawia — koniec wymiarów pod ramką i na rurze. Diagnostyka pokazuje rozmieszczenie wymiarów. |
| v0.3.12 | 2026-10-02 | Rozciągnięta średnica (dawny promień) zostaje dokładnie w miejscu promienia i jest przypięta — Tekla jej już nie przestawia. |
| v0.3.13 | 2026-10-02 | Wstawiane wymiary (wcięcie i średnica) mają firmowy styl z pliku atrybutów `#HFT_Dim_W_Standard` — Arial Narrow 2,5 mm zamiast Arial 3,5 mm. |
