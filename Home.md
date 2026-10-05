# RO Axis Dimension Remover

Aplikacja (.exe) dla **Tekla Structures 2025**, działa na rysunkach
pojedynczej części z profilem RO (rura okrągła). Od 2026-10-05 (PR #80) jeden
przycisk **„Posprzątaj wymiary”** robi po kolei na całym rysunku:

1. **Usuwa wymiary do osi** — kasuje wymiary proste,
   których koniec siedzi na teoretycznej osi rury przy skośnym cięciu
   (artefakt Tekli), na każdym widoku (dawniej jeden widok albo Shift + klik).
2. **Wstawia wymiar wcięcia** — dorysowuje
   długość i szerokość cięcia (cut fitting) policzone z geometrii bryły, żeby
   rysunek nie tracił informacji po skasowaniu wymiaru do osi.

Stan na **2026-10-02, wydanie v0.3.13** (zmiany od v0.3.3 — [Historia wersji](3-Historia-Wersji)).

---

## ⚠️ Zanim cokolwiek zrobisz: stan bezpieczeństwa

**`dryRun: false` w `MainForm.cs` — przycisk NAPRAWDĘ kasuje.** Aktualna
reguła (v6) przeszła [bramę bezpieczeństwa](8-Brama-Bezpieczenstwa)
2026-09-23. Wcześniejsze wersje v1, v2, v4 i v5 zostały przyjęte i potem
okazały się błędne; v1, v2 i v5 (co udokumentowano) skasowały dobre wymiary
na żywym modelu.

Ograniczenia zakresu (guardy) w kodzie:

| Guard | Gdzie | Od |
|---|---|---|
| Tylko `SinglePartDrawing` (allowlista — inne typy rysunków blokowane, dopóki nie zostaną zmierzone) | kasowanie i wstawianie | v0.3.1 |
| Widok musi zawierać część o profilu `RO…` | kasowanie | v0.3.0 |
| Ściana cięcia o kącie < 6,5° pomijana (proste zakończenie rury) | wstawianie | v0.3.0 (10°), v0.3.5 (6,5°) |
| Gięta rura (łuk poręczy) pomijana — oś z `Part.GetCenterLine`, prosta = wszystkie odcinki osi w jednym kierunku | kasowanie i wstawianie | v0.3.4 |

**Zawsze sprawdź `dryRun` wprost w pliku, na branchu, z którego korzystasz —
nie ufaj temu opisowi.** Tryb konsolowy (`--diag-*`) ma `dryRun: true` na
sztywno, na zawsze.

---

## Dla kogo jest ta dokumentacja

### Przejmujesz projekt (człowiek albo model)

| # | Strona | Dlaczego w tej kolejności |
|---|---|---|
| 1 | [Reguła kasowania](2-Regula-i-Algorytm) | Co program kasuje i dlaczego tak |
| 2 | [Wymiar wcięcia](9-Wymiar-Wciecia) | Co program wstawia i skąd bierze geometrię |
| 3 | [Historia wersji](3-Historia-Wersji) | Sześć wersji reguły i dlaczego każda poprzednia była zła |
| 4 | [Fakty o API Tekli](5-API-Tekli) | Pułapki specyficzne dla wymiarów, widoków i brył |

⚠️ **Historii wersji nie pomijaj.** Każdy błąd z tej listy przeszedł jakąś
formę testu, zanim wyszedł na żywym rysunku.

### Coś działa nie tak / testujesz zmianę

→ [Diagnostyka](6-Diagnostyka) — tryb konsolowy bez GUI, wszystkie
przełączniki `--diag-*`, jak czytać log.

### Wydajesz nową wersję albo ruszasz kod

→ [Budowanie i wydawanie](7-Budowanie-i-Wydawanie).

### Zmieniasz regułę kasowania albo wstawiania

→ [Brama bezpieczeństwa](8-Brama-Bezpieczenstwa) — obowiązkowa, od zera za
każdym razem, także dla TWORZENIA wymiarów.

---

## Cała lista stron

| Strona | Zawartość |
|---|---|
| [1. Architektura](1-Architektura) | Pliki, klasy, przepływ sterowania |
| [2. Reguła kasowania](2-Regula-i-Algorytm) | Reguła v6 krok po kroku, stałe i ich pochodzenie |
| [3. Historia wersji](3-Historia-Wersji) | v1–v6 i wydania: co było źle, jak naprawiono |
| [4. PUŁAPKA 5 (historia)](4-Pulapka-5) | Zamknięty błąd reguły v4 — wciąż najważniejsza lekcja o walidacji |
| [5. Fakty o API Tekli](5-API-Tekli) | Pułapki API zmierzone w tym projekcie |
| [6. Diagnostyka](6-Diagnostyka) | Tryb konsolowy, wszystkie `--diag-*` |
| [7. Budowanie i wydawanie](7-Budowanie-i-Wydawanie) | Kompilacja, instalator, release, gałęzie |
| [8. Brama bezpieczeństwa](8-Brama-Bezpieczenstwa) | Proces zatwierdzania zmiany reguły |
| [9. Wymiar wcięcia](9-Wymiar-Wciecia) | Algorytm wstawiania: ściana cięcia, cięciwy, wybór widoku |
| [10. Dziennik 2026-09](10-Dziennik-2026-09) | Dziennik sesji 23–29.09: skąd wzięły się reguły, guardy i progi (przeniesiony z `AGENTS.md`) |

---

## Najważniejsze, co trzeba wiedzieć

### Nie waliduj reguły przez jej własny dry-run

Dry-run i realne kasowanie używają tego samego kodu, więc zawsze się zgodzą —
także gdy oba są błędne. Reguła v4 przeszła trzy takie „czyste” testy.
Waliduj pytaniem „czy rysunek nadal opisuje wszystko, co musi opisywać?”,
zadanym operatorowi bez podpowiadania odpowiedzi.

### Dry-run nie widzi, co Tekla zrobi po `Insert()`

Przy wstawianiu trzy błędy (fałszywy sukces `Insert()`, wymiar po skosie,
szerokość i długość w złych widokach) wyszły dopiero po realnym insercie i
obejrzeniu rysunku. Dry-run liczy geometrię, nie sprawdza renderowania.

### Dla rury lokalny punkt referencyjny leży DOKŁADNIE na osi

Każdy wymiar od tego punktu (promień, całkowita długość) „dotyka osi” w
prostym teście współrzędnych, mimo że jest poprawny. Stąd większość historii
błędów — patrz [Historia wersji](3-Historia-Wersji).

### Reguły projektowano tylko na rysunkach pojedynczej części

Na rysunku zespołu (balustrada ze śrubami i płytkami) reguła kasowania dała
14 fałszywych kandydatów. Stąd guard `SinglePartDrawing` w v0.3.1.

---

## Znane słabe punkty

Stan na v0.3.4. Szczegóły w [Wymiar wcięcia](9-Wymiar-Wciecia), sekcja
„Znane ograniczenia”.

- **Gięte rury (łuki poręczy) — do v0.3.3 NIE klikać „Usuń”, od v0.3.4
  program je pomija.** Reguła kasowania była projektowana dla prostych rur. Na łuku oś „od początku do końca
  części” to cięciwa łuku, więc prawie każdy wymiar wygląda jak wymiar do
  osi: na jednym sprawdzonym rysunku reguła oznaczyła 10 z 15 wymiarów, w
  tym te opisujące gięcie. Skan modelu z 2026-09-29: 13 z 74 rysunków z
  kandydatami to łuki. Od v0.3.4 widok z giętą rurą jest pomijany przy
  kasowaniu, a gięta część przy wstawianiu (komunikat „zawiera giętą
  rurę”). Reguła dla łuków po prostu nie działa — wymiary na łuku
  poprawia się ręcznie.
- **Krótkie rury: „Usuń” kasuje całkowitą długość — v0.3.5 i starsze.**
  Rura krótsza niż 300 mm traci wymiar całkowitej długości, jeśli stoi on w
  klikniętym widoku, a „Wstaw” go nie odtwarza. Poprawione w v0.3.6
  (warunek „w obrębie ścięcia”); w starszych wersjach na krótkich rurach
  sprawdzić długość po „Usuń”.
- **Szara strefa filtra kąta, 8–9° — rozstrzygnięta 2026-09-30** (v0.3.5).
  Operator ocenił koniec 8,7° jako ścięty, próg obniżony z 10° do 6,5°.
  W v0.3.4 i starszych na pięciu rysunkach z końcem 8,4–8,8° „Usuń”
  kasuje wymiary do osi, a „Wstaw” nic nie dodaje — tam dopisać długość
  skosu ręcznie albo zaktualizować do v0.3.5.

- **Położenie wstawionych wymiarów bywa złe:** przy krawędzi albo za
  krawędzią arkusza, linia wymiarowa na środku rury, wejście w obszar
  sąsiedniego widoku. Kierunek odsunięcia to heurystyka, a skali i marginesu
  szablonu nie da się odczytać z API, więc poprawia się to ręcznie w Tekli.
- **Mała próba:** na żywo przetestowano 6 z 74 rysunków, na których skan
  modelu znalazł kandydatów do usunięcia.
- **Nierozwiązana zagadka z 2026-09-24:** operator odrzucił wymiar wcięcia na
  końcu 45°, choć drugi koniec pod tym samym kątem zaakceptował. Program nie
  ma reguły, która by to odróżniła.
- **Wybór widoku do kasowania** wymaga kliknięcia w linię części. Klik w
  pusty obszar widoku potrafi zawiesić program; Esc w Tekli przerywa
  zawieszenie i pokazuje listę widoków w oknie programu.
- **Widoku z samymi wymiarami do osi się nie klika.** Po „Usuń” zostałby
  pusty. „Wstaw” poradzi sobie od v0.3.3 (styl z innego widoku), ale na
  jedynym sprawdzonym rysunku wymiar wszedł wtedy w obszar sąsiedniego widoku.

---

## Repozytorium

- Kod: [github.com/HoldFort-Bananza/RO-Axis-Dimension-Remover](https://github.com/HoldFort-Bananza/RO-Axis-Dimension-Remover)
- Instalator: [Releases](https://github.com/HoldFort-Bananza/RO-Axis-Dimension-Remover/releases) — aktualnie **v0.3.13**
- Pełna, szczegółowa baza wiedzy (z numerami rysunków testowych): `AGENTS.md`
  w repozytorium kodu. Wiki jest skrótem bez identyfikatorów rysunków.
- Dziennik sesji 23–29.09 (numeracja rysunków, pełny przebieg prac):
  [Dziennik 2026-09](10-Dziennik-2026-09).

> Wiki jest osobnym repozytorium git. Aktualizuje się ją **od razu po**
> commicie w kodzie. Patrz [Budowanie i wydawanie](7-Budowanie-i-Wydawanie).
