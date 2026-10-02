# 1. Architektura

Klasy logiki bez wiedzy o UI, cienki formularz, punkt wejścia z trybem
konsolowym dla automatyzacji.

## Pliki

| Plik | Zawartość |
|---|---|
| `RoAxisDimensionService.cs` | Kasowanie, zero UI, klasa statyczna. Metoda `RemoveAxisDimensions(Drawing, ViewBase, Action<string> log, bool dryRun)` zwraca liczbę skasowanych (w dry-run: znalezionych) wymiarów. Na wejściu dwa guardy: `SinglePartDrawing` i `ViewHasRoProfile`. Potem `TouchesAxis` + filtr długości własnej. Patrz [Reguła kasowania](2-Regula-i-Algorytm). |
| `NotchPilot.cs` | Tworzenie wymiaru wcięcia. `InsertMissing(Drawing, log, dryRun)` — używane przez przycisk; woła `StretchRadiusToDiameter` (promień przy skosie → pełna średnica) i `InsertResolvedIfMissing` (wzorzec stylu z widoku docelowego, a gdy go nie ma — z innego widoku). `InsertWidth`/`InsertLength` (z punktem odniesienia od istniejącego wymiaru do osi) — używane już tylko przez diagnostykę. Tu też jest **cała geometria** (`CutFaces`, `FindChord`, `Centroid`, `ToViewSpace`, `BeamAxis`, filtr kąta `MinCutAngleDegrees`) — jedyna kopia, z której korzysta też diagnostyka. Nazwa „Pilot” historyczna, kod jest produkcyjny od v0.3.0. Patrz [Wymiar wcięcia](9-Wymiar-Wciecia). |
| `MainForm.cs` | UI: dwa przyciski, log do okna i do pliku (`logs/` obok `.exe`). Log w oknie czyści się dopiero przy operacji na innym rysunku (`BeginLog`, porównanie Mark) — kolejne operacje na tym samym rysunku dopisują się pod spodem. Pasek „nowsza wersja” (z `UpdateCheck`) pojawia się u góry i przesuwa pozostałe kontrolki w dół. `dryRun: false` w `RunButton_Click`. Wybór widoku przez `Picker.PickPoint`, Esc → lista widoków w oknie. |
| `Program.cs` | Punkt wejścia. Bez argumentów: GUI. Z `--diag-*`: tryb konsolowy przez `DiagRunner` (jeden `switch`). Nieznany przełącznik albo brak wymaganego `"[Mark]"` uruchamia GUI. |
| `DiagRunner.cs` | Wszystkie tryby diagnostyczne — **świadomie trwały element projektu**. `dryRun` na sztywno `true`, na zawsze. Geometrię bierze z `NotchPilot` (do 2026-09-29 miał własne kopie, które mogły się rozjechać z produkcją). Patrz [Diagnostyka](6-Diagnostyka). |
| `UpdateCheck.cs` | Sprawdza w tle przy starcie, czy na GitHubie jest nowsza wersja (cisza przy braku internetu/błędzie). |
| `TeklaWindowFocus.cs` | Po realnym usunięciu przełącza fokus Windows na okno Tekli (Win32 `SetForegroundWindow`), żeby Ctrl+Z trafił tam, gdzie ma. **Nie wołać przed startem Pickera** — pogłębiało zawieszanie się `PickPoint`. |
| `installer/setup.iss`, `fetch-dependencies.ps1`, `TeklaEULA.txt` | Instalator Inno Setup — nie dołącza bibliotek Tekli (EULA Trimble), dociąga je z NuGet po instalacji. |

## Przepływ — przycisk „Usuń wymiary do osi”

```
RunButton_Click
  → DrawingHandler.GetConnectionStatus(); GetActiveDrawing()
  → Shift wciśnięty? → RemoveAxisDimensions po kolei na każdym widoku arkusza
      (DiagRunner.SheetViews), bez Pickera; każdy widok osobny CommitChanges
  → Picker.PickPoint (klik w widok w Tekli)
      Esc w Tekli → PickerInterruptedException → PickViewFromList (lista w oknie)
  → RoAxisDimensionService.RemoveAxisDimensions(drawing, view, Log, dryRun: false)
      ├─ drawing nie jest SinglePartDrawing → log, koniec
      ├─ widok bez części RO → log, koniec
      └─ dla każdego StraightDimension: TouchesAxis && długość ≤ 300 mm && w obrębie ścięcia → Delete()
     → drawing.CommitChanges()
  → TeklaWindowFocus.BringToFront (tylko gdy !dryRun)
```

## Przepływ — przycisk „Wstaw wymiar wcięcia”

```
InsertNotchButton_Click
  → GetActiveDrawing()
  → NotchPilot.InsertMissing(drawing, Log)
      ├─ drawing nie jest SinglePartDrawing → log, koniec
      └─ dla każdej unikalnej części (po ModelIdentifier):
           Model.SelectModelObject → GetSolid() → ściany cięcia (≥ 6,5°)
           → cięciwa długości i szerokości → widok, w którym jest płaska
           → brak takiego wymiaru? Insert() + CommitChanges() + ponowny odczyt
              (styl z pliku #HFT_Dim_W_Standard od v0.3.13)
           → dla cięciwy długości: promień od czubka do osi → średnica
              (Insert() nowego, dopiero potem Delete() starego)
```

Przyciski są **osobne** — nie ma jednego przepływu „skasuj i od razu wstaw”.
`InsertMissing` nie zależy od tego, czy wymiar do osi jeszcze istnieje, więc
kolejność kliknięć nie ma znaczenia.

## Tryb konsolowy

`Program.Main --diag-…` → odpowiednia metoda `DiagRunner`. Każda ścieżka
albo woła produkcyjny kod z `dryRun: true`, albo tylko czyta. Automatyzacja
(w tym agent AI) nie klika w `MainForm` — to jedyny sposób, żeby sprawdzić
regułę bez człowieka przy przycisku. Lista przełączników:
[Diagnostyka](6-Diagnostyka).
