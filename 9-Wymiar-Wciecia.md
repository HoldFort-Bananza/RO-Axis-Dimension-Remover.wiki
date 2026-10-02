# 9. Wymiar wcięcia (cut fitting)

Po skasowaniu wymiaru do osi rysunek traci informację o skosie. Przycisk
„Wstaw wymiar wcięcia” dorysowuje w to miejsce **długość i szerokość cięcia**
policzone z geometrii bryły. Kod: `NotchPilot.InsertMissing`. Produkcyjny od
v0.3.0, potwierdzony wizualnie przez operatora na pięciu rysunkach (jedna
ściana cięcia ~19,9°, dwie ściany 45°, koniec prosty + koniec 45°, podwójny
skos ~37° i ~64°, rura z końcami 45° i 19,9°).

## Algorytm

1. **Guard:** tylko `SinglePartDrawing` (v0.3.1). Na zespole metoda
   przeszłaby po wszystkich częściach — nikt nie potwierdził, że biuro chce
   wymiarów wcięcia na zespołach.
2. **Części:** każda unikalna część rysunku (po `ModelIdentifier` — ta sama
   część bywa w kilku widokach) → `Model.SelectModelObject` → `TSM.Part` →
   `GetSolid()`.
3. **Ściana cięcia:** ściana z więcej niż jedną pętlą (rura → pierścień) i
   normalną nierównoległą do osi belki. Z pętli bierze się tylko zewnętrzną
   (większy rozstaw własnych wierzchołków).
4. **Filtr kąta:** kąt cięcia = `acos(najkrótsza / najdłuższa cięciwa)`.
   Ściana poniżej `MinCutAngleDegrees = 6,5°` (do v0.3.4: 10°) jest pomijana w całości —
   praktycznie proste zakończenie rury.
5. **Cięciwy:** dla każdej pary wierzchołków zewnętrznej pętli środek cięciwy
   i jego odległość od centroidu. Pary „przez środek” (najmniejszy offset, z
   tolerancją): najdłuższa = długość cięcia, najkrótsza = szerokość. Odporne
   na kolejność wierzchołków.
6. **Wybór widoku:** każdą cięciwę przelicza się do układu KAŻDEGO widoku
   (`View.DisplayCoordinateSystem`, ręczna transformacja — patrz
   [Fakty o API Tekli](5-API-Tekli)). Wymiar wstawia się w tym jednym
   widoku, w którym cięciwa wychodzi **płasko** (`Z ≈ 0`). Więcej niż jeden
   płaski widok = niejednoznaczne, program się wstrzymuje.
7. **Już jest?** `HasSameDimension` — jeśli taki wymiar istnieje, nic
   (normalny, częsty przypadek). Nie wstawia duplikatów.
8. **Kierunek pomiaru:** z **osi belki** (`TSM.Beam.StartPoint/EndPoint`,
   przeliczonej do widoku). Długość = rzut cięciwy na kierunek równoległy do
   osi, szerokość = na prostopadły. Wymiar nigdy nie idzie po skosie.
9. **Styl:** od v0.3.13 z pliku atrybutów `#HFT_Dim_W_Standard` (Arial
   Narrow 2,5 mm) — styl odczytany z istniejącego wymiaru Tekla ignoruje
   ([API Tekli](5-API-Tekli)). Nadal musi istnieć jakiś `StraightDimension`
   w tym widoku, a gdy widok jest pusty — w innym widoku (od v0.3.3).
   Kierunek odsunięcia linii wymiarowej (`side`) = `UpDirection` wzorca obrócone
   o 90° — heurystyka, nie pomiar. Szerokość (od 2026-10-01): `Up` wzdłuż
   osi, zwrócone od środka rury w stronę opisywanego końca — wcześniej obie
   szerokości (po jednej na koniec) miały ten sam zwrot i Tekla stawiała je
   jedna na drugiej za dalekim końcem.
   Długość (od v0.3.10, PR #62): `Up` prostopadle do osi,
   odwrócone, gdy inny widok arkusza (`View.Origin`) leży tylko po tej
   stronie — wcześniej w dolnym z dwóch widoków jeden nad drugim długość
   wchodziła w ramkę górnego (5 rysunków). Zmierzone `--diag-view-bounds`:
   lokalne +Y widoku = +Y arkusza. Dry-run 61 rysunków: 34 z 56 długości
   odwrócone, zero innych różnic.
   **Odstęp (od PR #68, 2026-10-02):** wymiary Tekli z tym samym `Up` stoją
   w widoku na wspólnych liniach (`StartPoint·Up + Distance`). Nowy wymiar
   idzie na najbliższą linię za własnymi końcami, na której nic nie zachodzi
   zakresem; zajęta — rząd dalej (10 mm na papierze × skala widoku); brak
   linii w tę stronę — 10 mm na papierze od własnego końca. Wcześniej
   `Distance` było kopiowane z przypadkowego wymiaru-wzorca.
   Rozciągnięta średnica (od PR #73) staje na linii starego promienia
   (`StartPoint·Up + Distance` promienia) i też jest przypinana `Fixed` —
   wcześniej Tekla przestawiała ją jak każdy wymiar `Free`.
10. **Insert:** `Insert()` + `CommitChanges()`, potem **ponowny odczyt widoku**;
    sukces logowany dopiero, gdy wymiar faktycznie tam jest. „Już jest”
    porównuje końce **i kierunek pomiaru** (`UpDirection`) — patrz niżej.
11. **Promień → średnica** (od 2026-09-29, `StretchRadiusToDiameter`): w
    widoku, gdzie cięciwa długości jest płaska, płaski wymiar od czubka
    cięcia (koniec cięciwy, tolerancja 0,01 mm) do osi rury (połowa średnicy
    w poprzek) zostaje zastąpiony wymiarem od czubka do czubka — pełna
    średnica zamiast promienia. Prośba operatora: promień przy skosie ma
    sięgać przez całą rurę. Nowy wymiar dostaje styl, kierunek i odsunięcie
    starego; stary jest kasowany dopiero po udanym wstawieniu. Wymiar musi
    też mierzyć **w poprzek** rury (`UpDirection` wzdłuż osi). Bez tego
    warunku (błąd v0.3.2) łapał się wymiar całkowitej długości rury — od
    punktu referencyjnego na osi do czubka cięcia — i zostałby zamieniony na
    42 mm. W v0.3.3–v0.3.5 był też drugi warunek: koniec na osi w obrębie
    cięcia. Od v0.3.6 zdjęty — odrzucał promień idący od czubka do osi na
    DRUGIM końcu krótkiej rury, a wymiar w poprzek od czubka do osi zawsze
    pokazuje promień, niezależnie od miejsca na osi.
    Sprawdzone na trzech rysunkach (podwójny skos, cięcie 19,9°, rura z
    końcami 45° i 19,9°, na której długość całkowita musiała przetrwać).

Rozciągnięta średnica i długość wcięcia mają **identyczne końce** (oba od
czubka do czubka), różnią się tylko kierunkiem pomiaru. Dlatego porównanie
„już jest” uwzględnia `UpDirection` — inaczej jedna udawałaby drugą.

## Dlaczego tak, a nie prościej

- **Niezależne od wymiaru do osi.** Pierwsza wersja szukała punktu odniesienia
  po istniejącym wymiarze do osi. Po kaskadowym skasowaniu łańcucha wymiarów
  nie było od czego zacząć. `InsertMissing` idzie prosto po geometrii — działa
  tak samo na świeżym rysunku, po częściowym wstawieniu i po kasowaniu.
- **Szerokość i długość mogą trafić do RÓŻNYCH widoków.** W danym widoku
  płaska jest zawsze tylko jedna z dwóch cięciw danej ściany — krótki kierunek
  owalu „ucieka w głąb kartki” w widoku, który pokazuje długi płasko, i
  odwrotnie. Operator zaakceptował to wprost: jeden wymiar nie może być
  rozdzielony między ramki, ale długość i szerokość tego samego końca mogą być
  w różnych — byle nic się nie nakładało i nie wychodziło poza ramkę.
- **Filtr płaskości jest konieczny.** Wymiar z niepłaskiej cięciwy pokazuje
  `0,00 mm` (rzut na kierunek pomiaru wychodzi zerowy).
- **Pod dokładnie 45° długość i szerokość wychodzą równe** (rzut przekątnej
  na oba kierunki). Operator potwierdził to jako poprawne.

## Weryfikacja liczb

Niezależna trygonometria zgadza się z pomiarem z bryły:

| Kąt cięcia | Średnica | `średnica / cos(kąt)` | Zmierzona długość |
|---|---|---|---|
| 19,9° | 42,4 mm | 45,10 mm | 45,09 mm |
| 45° | 42,4 mm | 59,96 mm | 59,96 mm |

Kąty liczone z geometrii zgadzają się z własnymi adnotacjami kąta Tekli na
rysunkach (np. `4,75°`/`44,90°`, `39,14°`/`64,69°`).

## Znane ograniczenia (świadomie zaakceptowane)

- **„Ma ścianę cięcia” ≠ „potrzebuje wymiaru wcięcia”.** Na jednym rysunku
  operator odrzucił wymiar na końcu o tym samym kącie ~45° co zaakceptowany
  drugi koniec. Filtr kąta tego nie tłumaczy; hipotezy „jest adnotacja kąta”
  i „typ widoku” obalone danymi. Część zniknęła wtedy z modelu, a skan z
  2026-09-29 znów ją znalazł (Rysunek B z [Historii wersji](3-Historia-Wersji))
  — od tego czasu nikt tego końca nie sprawdzał. Blokada rysunku zdjęta
  świadomie, z wiedzą o tym ryzyku.
- **Próg 6,5° to szacunek** — pomiędzy ~4,8° (operator: płaskie) a 8,4°
  (najniższy kąt końca ocenionego jako ścięty). Do v0.3.4 próg był 10° i
  pięć rysunków z końcem 8,4–8,8° traciło przy „Usuń” wymiary do osi bez
  zamiennika. 2026-09-30 operator ocenił taki koniec na żywo (8,7°): jest
  ścięty, wymiar do osi pokazywał „pół ścięcia”, pełna długość skosu ma
  zostać. Kąt każdej ściany i to, czy filtr ją przepuszcza, pokazuje
  `--diag-notch-raw`.
- **Położenie wstawionego wymiaru bywało złe.** Zaobserwowane: długość przy
  krawędzi albo za krawędzią arkusza, linia szerokości na środku rury,
  długość wchodząca w obszar sąsiedniego widoku. Część przyczyny: wymiar
  wstawiony z `Placing=Free` Tekla sama przestawia (siatka co 5 mm papieru,
  omijanie kolizji). Od PR #68 nowe wymiary stoją na rzędach Tekli i są
  przypięte `Fixed` (patrz [API Tekli](5-API-Tekli)). Kierunek odsunięcia
  (`side`) dalej jest heurystyką, a marginesu szablonu `.lay` nie da się
  odczytać z API — w ciasnych miejscach poprawka ręczna w Tekli.
  Wykrywanie wyjścia za arkusz zbadane i porzucone.
- **Pusty widok po „Usuń”.** Widok, w którym były tylko wymiary do osi (na
  rurze z końcami 45° i 19,9° dolny widok miał tylko `21` i `8`, oba z
  głębią Z, więc słusznie kasowane), po „Usuń” zostaje bez żadnego wymiaru.
  Do v0.3.2 „Wstaw” nie miał wtedy skąd wziąć stylu i wstrzymywał się —
  koniec zostawał bez opisu. Od v0.3.3 styl bierze z innego widoku tego
  rysunku (`InsertResolvedIfMissing`), ale wymiar postawiony stylem obcego
  widoku może wejść w sąsiednią ramkę. **Zasada operatora: takiego widoku
  się nie klika** — „Usuń” działa tylko na widoku wskazanym kliknięciem.
- **Przyciski są osobne.** Jeden przepływ „skasuj i od razu wstaw” nie jest
  zrobiony — nikt jeszcze o to nie poprosił.
