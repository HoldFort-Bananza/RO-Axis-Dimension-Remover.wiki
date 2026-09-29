# 4. PUŁAPKA 5 — zamknięta (historia reguły v4)

> ✅ **Zamknięta 2026-09-23.** Reguła v4, której dotyczył ten błąd, już nie
> istnieje w kodzie — v5/v6 kasuje wszystkie wymiary do osi bez dedupu, więc
> pytanie „duplikat czy nie” w ogóle nie występuje. Issue
> [#18](https://github.com/HoldFort-Bananza/RO-Axis-Dimension-Remover/issues/18)
> zamknięte. Strona zostaje, bo lekcja o walidacji (niżej) jest wciąż
> najważniejszą w projekcie.

## Na czym polegał błąd

Zgłoszenie operatora: **„usuwa jeden poziomy, jeden pionowy”**. Operator miał
rację od pierwszego zgłoszenia.

Reguła v4 grupowała wymiary do osi po bliskości i w każdej grupie kasowała
„duplikat”, zostawiając największą wartość. Para `21`/`21` na Rysunku B
wyglądała dla niej jak duplikat: oba dotykają osi ✓, oba krótkie ✓, oba
blisko siebie ✓, oba `21,0` ✓ → „kasuj jeden” → **ginęła cała jedna
informacja**.

```
21,0  Start=(5775,0; 0,0;  0,0)   End=(5796,2; 21,2; 0,0)
21,0  Start=(5775,0; 0,0; 21,2)   End=(5796,2; 21,2; 0,0)
```

## Mechanizm — pierwotna diagnoza i jej korekta

**Pierwotnie (błędnie co do mechanizmu):** dwa prostopadłe wymiary tego
samego skosu 45° — jeden poziomo, drugi pionowo, oba `21` tylko dlatego, że
kąt to dokładnie 45°.

**Po PUŁAPCE 6 (poprawnie):** pierwszy wymiar ma `Z = 0` na obu końcach — to
zwykły, płaski wymiar **promienia rury**, który musi zostać. Drugi ma `Z`
zmieniające się `0 → 21,2` — to faktyczny **artefakt skośnego cięcia**. Ten sam
wzorzec „promień + artefakt” pojawił się potem na Rysunku C (`21`/`8`). Patrz
[Historia wersji](3-Historia-Wersji), v5 i v6.

Wniosek „to nie duplikat, nie kasować po wartości” był trafny — tylko powód
był inny, niż sądzono.

## Dlaczego wyświetlana wartość nie wystarcza

`Dimension.Value` to RZUT rozpiętości `StartPoint`→`EndPoint` na kierunek
pomiaru, nie surowa odległość (patrz [Fakty o API Tekli](5-API-Tekli)). Dwa
zupełnie różne wymiary mogą pokazywać tę samą liczbę.

## Najważniejsza lekcja: dlaczego trzy „czyste” testy tego nie złapały

Testy v4 sprawdzały, czy realne kasowanie zgadza się z przewidywaniem
dry-runu tej samej reguły — to tautologia, zawsze się zgodzi, także gdy oba
są błędne. Pytanie do operatora miało wbudowane założenie („usuwa jeden z
pary duplikatów, poprawnie?”), więc potwierdzenie dotyczyło ramki pytania,
nie geometrii.

**Waliduj pytaniem „czy rysunek nadal opisuje wszystko, co musi opisywać?”,
zadanym bez podpowiadania odpowiedzi.** Pełna procedura:
[Brama bezpieczeństwa](8-Brama-Bezpieczenstwa).

Podobna lekcja wróciła przy PUŁAPCE 6: dry-run v5 wprost pokazał `21 mm` jako
kandydata i operator się zgodził — dopiero przy realnym użyciu zauważył, że to
promień, potrzebny na budowie. Przejście bramy nie jest gwarancją; zgłoszenie
z żywego użycia ma pierwszeństwo przed wcześniejszym „tak”.
