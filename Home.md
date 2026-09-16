# RO Axis Dimension Remover

Aplikacja (.exe) dla **Tekla Structures 2025**. Jedno kliknięcie ma kasować
nadmiarowy wymiar prosty (`StraightDimension`) "do osi" na profilach RO
(rura okrągła) w widokach przekroju/detalu miejsc łączenia.

Bez okien dialogowych, bez podawania parametrów — jeden przycisk.

---

## ⚠️ Zanim cokolwiek zrobisz: stan bezpieczeństwa

**`dryRun: true` w `MainForm.cs` — przycisk NIC nie kasuje, tylko loguje.**
Aktualna reguła wykrywania (v4) ma znany, zdiagnozowany błąd (**PUŁAPKA 5**):
potrafi skasować poprawny wymiar zamiast duplikatu. Dwie wcześniejsze wersje
reguły (v1, v2) NAPRAWDĘ skasowały dobre wymiary na żywym modelu, zanim
ktoś to zauważył.

**Zawsze sprawdź `dryRun` wprost w pliku, na branchu z którego korzystasz —
nie ufaj temu opisowi.** Szczegóły: [Brama bezpieczeństwa](8-Brama-Bezpieczenstwa).

---

## Dla kogo jest ta dokumentacja

### Przejmujesz projekt (człowiek albo model)

Przeczytaj w tej kolejności:

| # | Strona | Dlaczego w tej kolejności |
|---|---|---|
| 1 | [Reguła i algorytm](2-Regula-i-Algorytm) | Sedno: co program liczy i dlaczego tak |
| 2 | [Historia wersji](3-Historia-Wersji) | Cztery wersje reguły, dwie skasowały dobre wymiary na żywo |
| 3 | [PUŁAPKA 5](4-Pulapka-5) | Aktualny, otwarty błąd — jedyny priorytet projektu |
| 4 | [Fakty o API Tekli](5-API-Tekli) | Pułapki specyficzne dla wymiarów i profilu RO |

⚠️ **Historii wersji nie pomijaj.** v4 przeszło "bramę bezpieczeństwa" trzy
razy i mimo to okazało się błędne — patrz [PUŁAPKA 5](4-Pulapka-5), sekcja
"dlaczego trzy czyste testy tego nie złapały".

### Coś działa nie tak / testujesz zmianę

→ [Diagnostyka](6-Diagnostyka) — tryb konsolowy bez GUI, jak czytać log `[diag]`.

### Wydajesz nową wersję albo ruszasz kod

→ [Budowanie i wydawanie](7-Budowanie-i-Wydawanie) — kompilacja, instalator,
release, gałęzie `dev`/`release`, `gh` CLI.

### Zmieniasz regułę wykrywania

→ [Brama bezpieczeństwa](8-Brama-Bezpieczenstwa) — proces, przez który MUSI
przejść każda zmiana reguły przed włączeniem realnego kasowania. Nie jest
opcjonalny i nie dziedziczy zaufania z poprzedniego przejścia.

---

## Cała lista stron

| Strona | Zawartość |
|---|---|
| [1. Architektura](1-Architektura) | Pliki, klasy, przepływ sterowania (GUI i tryb konsolowy) |
| [2. Reguła i algorytm](2-Regula-i-Algorytm) | Aktualna reguła v4 krok po kroku, ze stałymi i ich pochodzeniem |
| [3. Historia wersji](3-Historia-Wersji) | v1–v4: co było źle, jak naprawiono, co to naprawiło a co zepsuło |
| [4. PUŁAPKA 5](4-Pulapka-5) | Aktualny otwarty błąd — diagnoza, przykład liczbowy, kierunek naprawy |
| [5. Fakty o API Tekli](5-API-Tekli) | Pułapki specyficzne dla wymiarów rysunkowych i profilu RO |
| [6. Diagnostyka](6-Diagnostyka) | Tryb konsolowy, format logu `[diag]`, jak czytać wynik |
| [7. Budowanie i wydawanie](7-Budowanie-i-Wydawanie) | Kompilacja, instalator, GitHub Release, gałęzie, `gh` CLI |
| [8. Brama bezpieczeństwa](8-Brama-Bezpieczenstwa) | Proces zatwierdzania zmiany reguły — obowiązkowy, od zera za każdym razem |

---

## Co robi program — w skrócie

Tekla czasem auto-generuje wymiar prosty, którego jeden koniec siedzi na
teoretycznej **osi** profilu RO (współrzędna promienia ≈ 0) zamiast na jego
widocznej powierzchni — typowo przy skosie/ucięciu pod kątem, gdzie
powierzchnia nie ma jednego jednoznacznego punktu odniesienia. Czasem taki
wymiar jest **jedyny i potrzebny** (opisuje długość profilu przy skosie), a
czasem jest **duplikatem** innego wymiaru opisującego to samo miejsce — i
tylko duplikat ma zniknąć.

Odróżnienie tych dwóch przypadków jest dokładnie tym, co reguła próbuje (i na
razie nie do końca potrafi) zrobić poprawnie. Szczegóły:
[Reguła i algorytm](2-Regula-i-Algorytm).

---

## Najważniejsze, co trzeba wiedzieć

### `Dimension.Value` to kolekcja, nie liczba

Trzeba iterować i szukać pierwszego elementu z właściwością `Value` dającą
się sparsować jako liczba. Zmierzone na żywym rysunku przez zrzut refleksją.
Patrz [Fakty o API Tekli](5-API-Tekli).

### Dla rury okrągłej lokalny punkt referencyjny (X=0) leży DOKŁADNIE na osi

To nie jest awaria API — to definicja układu współrzędnych profilu. Wymiar
całkowitej długości profilu "dotyka osi" wg prostego testu współrzędnych,
mimo że jest całkowicie poprawny. Stąd większość historii błędów w tym
projekcie — patrz [Historia wersji](3-Historia-Wersji).

### Nie waliduj reguły przez jej własny dry-run

**Najważniejsza lekcja z tego projektu.** Dry-run i realne kasowanie używają
tego samego kodu, więc zawsze się zgodzą — także gdy oba są błędne. v4
przeszło trzy takie "czyste" testy i mimo to okazało się mieć poważny błąd.
Waliduj pytaniem "czy rysunek nadal opisuje wszystko, co musi opisywać?", nie
porównaniem z przewidywaniem tego samego kodu. Szczegóły:
[PUŁAPKA 5](4-Pulapka-5) i [Brama bezpieczeństwa](8-Brama-Bezpieczenstwa).

---

## Repozytorium

- Kod: [github.com/HoldFort-Bananza/RO-Axis-Dimension-Remover](https://github.com/HoldFort-Bananza/RO-Axis-Dimension-Remover)
- Instalator: [Releases](https://github.com/HoldFort-Bananza/RO-Axis-Dimension-Remover/releases) — aktualnie **v0.2.4** (`dryRun: true`)
- Otwarty błąd: [issue #18](https://github.com/HoldFort-Bananza/RO-Axis-Dimension-Remover/issues/18) (PUŁAPKA 5)

> Wiki jest osobnym repozytorium git. Aktualizuje się ją **od razu po**
> commicie w kodzie — nie da się tego zrobić w jednym commicie. Patrz
> [Budowanie i wydawanie](7-Budowanie-i-Wydawanie).
