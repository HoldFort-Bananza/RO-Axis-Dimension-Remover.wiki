# 8. Brama bezpieczeństwa

To NIE jest proceduralna formalność. Dwie kolejne wersje reguły wykrywania
(v1, v2) NAPRAWDĘ skasowały dobre wymiary na żywym modelu, zanim ktoś to
zauważył. v3 gubiło wszystkie wymiary do osi na jednym z rysunków
testowych. v4 przeszło tę bramę TRZY razy i mimo to okazało się mieć
poważny błąd (**PUŁAPKA 5**). v5 przeszła bramę i w pierwszym realnym użyciu
skasowała promień rury (**PUŁAPKA 6**). Wydana v0.3.2 przeszła testy na dwóch
rysunkach, a na trzecim zamieniłaby wymiar całkowitej długości rury na
`42` — patrz [Historia wersji](3-Historia-Wersji).

**Brama dotyczy też TWORZENIA wymiarów** ([Wymiar wcięcia](9-Wymiar-Wciecia)),
a nie tylko kasowania. Przy wstawianiu dry-run jest jeszcze słabszy: liczy
geometrię, ale nie widzi, co Tekla zrobi po `Insert()` — trzy błędy
(fałszywy sukces, wymiar po skosie, wymiary w złych widokach) wyszły dopiero
po realnym insercie i obejrzeniu rysunku. Pytanie do operatora przy
wstawianiu: „czy to wygląda poprawnie, nic się nie nakłada, nic nie wychodzi
poza ramkę?”.

**Każda KOLEJNA zmiana reguły wykrywania w tym projekcie musi przejść przez
tę samą bramę od nowa — nie dziedziczy zaufania z poprzedniego przejścia,
nawet jeśli poprzednia reguła była potwierdzona.**

## Dlaczego dotychczasowe potwierdzenia zawodziły

**Najważniejsza lekcja z tego projektu:** trzy "czyste" testy v4 sprawdzały,
czy realne kasowanie zgadza się z PRZEWIDYWANIEM DRY-RUN tej samej reguły —
a nie czy wynik jest POPRAWNY INŻYNIERSKO. To tautologia: dry-run i realny
przebieg używają tego samego kodu, więc zawsze się zgodzą, także gdy oba są
błędne.

Do tego pytanie do operatora było zwykle zadawane z już wbudowanym
założeniem ("usuwa jeden z pary duplikatów — poprawnie?"), więc
potwierdzenie dotyczyło ramki pytania, nie geometrii rysunku.

## Procedura — cztery kroki, w tej kolejności

### 1. Dry-run na WSZYSTKICH znanych rysunkach testowych

`--diag-mark "[Mark]"` (kasowanie) albo `--diag-notch-fill-dryrun "[Mark]"`
(wstawianie) dla każdego rysunku testowego — w pełni bezpieczne. Nowych
kandydatów do testów daje `--diag-find-candidates`. Szerzej:
[Diagnostyka](6-Diagnostyka).

**Sprawdź też przypadki, które NIE powinny nic dać** — inny profil (blacha),
inny typ rysunku (zespół). Guardy zakresu powstały właśnie z tego, że nikt
wcześniej tego nie sprawdził.

**Sprawdź też rysunek z wymiarem, który MA przetrwać** — podobnym do tego,
co zmiana rusza, ale innym. Rozciąganie promienia w v0.3.2 przeszło oba testy
na żywo, bo na żadnym z tych dwóch rysunków nie było wymiaru całkowitej
długości od osi do czubka cięcia. Na rysunkach, które go miały, spełniał
wszystkie warunki promienia i zostałby zamieniony na `42`. Błąd wyszedł
dopiero przy czytaniu dry-runu kolejnego rysunku ze skanu — już po wydaniu.
Pytanie przy wyborze rysunków testowych: „który istniejący wymiar wygląda
dla tej reguły jak cel, a nie jest nim?”, i znaleźć rysunek, który go ma.

### 2. Operator patrzy na ŻYWY rysunek w Tekli w momencie kliknięcia

Nie na sam log dry-run. `--diag-mark` otwiera rysunek na ekranie
(`SetActiveDrawing(d, true)`) właśnie po to, żeby to było możliwe od razu, z
poziomu tej samej sesji diagnostycznej.

### 3. Pytanie do operatora BEZ podpowiadania odpowiedzi

**Właściwe pytanie:** "czy rysunek nadal opisuje wszystko, co musi
opisywać?"

**Złe pytanie (przykład z v4):** "czy to poprawnie usunęło duplikat?" — już
zakłada, że para BYŁA duplikatem. Operator może potwierdzić ramkę pytania
("tak, usunęło jeden z dwóch"), nie geometryczną poprawność.

Formułując pytanie, świadomie unikaj słów, które przesądzają wynik:
"duplikat", "nadmiarowy", "poprawnie usunęło". Opisz TYLKO co się stało
("wymiar X zniknął, wymiar Y został") i zapytaj, czy to nadal opisuje
rysunek poprawnie.

### 4. Dopiero wtedy `dryRun: false`

Nie pytaj retorycznie "czy mogę włączyć realne kasowanie" i nie zakładaj
zgody z ogólnego "kontynuuj". Czekaj na wyraźne "tak" od człowieka,
konkretnie na TO pytanie.

## Co NIE liczy się jako przejście bramy

- ❌ Zgodność realnego kasowania z przewidywaniem własnego dry-run tej samej
  reguły (tautologia — patrz wyżej).
- ❌ Potwierdzenie operatora na pytanie, które już zakłada odpowiedź.
- ❌ Merge do brancha `release` (patrz
  [Budowanie i wydawanie](7-Budowanie-i-Wydawanie), sekcja "Gałęzie") — to
  organizacja kodu, nie weryfikacja poprawności.
- ❌ Flaga pre-release na GitHubie (v0.2.1 i v0.2.3 były pełnymi wydaniami z
  błędną regułą).
- ❌ Potwierdzenie z poprzedniej bramy dla INNEJ reguły, nawet jeśli oba
  rysunki testowe dały wtedy "dobry" wynik — [PUŁAPKA 5](4-Pulapka-5) jest
  dokładnie tym przypadkiem: v4 przeszło bramę, a mimo to miało błąd, który
  ta sama brama powinna była złapać, gdyby pytanie było sformułowane
  poprawnie.

## Ścieżka, która NIGDY nie dostaje realnego kasowania

Tryb konsolowy (`DiagRunner.cs`, wszystkie `--diag-*`) ma `dryRun`
na sztywno `true`, **na zawsze**, niezależnie od tego, jak dobrze
zweryfikowana jest reguła i niezależnie od stanu `MainForm.cs`. To ścieżka
wywoływana bez człowieka przy przycisku — automatyzacją, agentem AI. Jeśli
ktoś prosi o headless tryb, który NAPRAWDĘ kasuje — to dokładnie ten rodzaj
prośby, przy którym trzeba się zatrzymać i zapytać, nie zgadywać. Zobacz
[Architektura](1-Architektura).
