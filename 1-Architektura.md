# 1. Architektura

Kopiuje wzorzec z siostrzanego projektu w tym samym katalogu nadrzędnym
(`Radius Dimension Mover`) — jedna klasa logiki bez wiedzy o UI, cienki
formularz, punkt wejścia z trybem konsolowym dla automatyzacji.

## Pliki

| Plik | Zawartość |
|---|---|
| `RoAxisDimensionService.cs` | Cała logika wykrywania i kasowania, zero UI. Jedna publiczna metoda: `RemoveRedundantAxisDimensions(Drawing, Action<string> log, bool dryRun)`. |
| `MainForm.cs` | UI: jeden przycisk (`RunButton_Click`), log do okna i do pliku. `dryRun: true` na sztywno — patrz [Brama bezpieczeństwa](8-Brama-Bezpieczenstwa). |
| `Program.cs` | Punkt wejścia. Bez argumentów: GUI. Z `--diag-active` albo `--diag-mark "[Mark]"`: tryb konsolowy przez `DiagRunner`. |
| `DiagRunner.cs` | Headless runner dry-run — **świadomie trwały element projektu**, nie tymczasowe rusztowanie. `dryRun` na sztywno `true`, na zawsze, niezależnie od stanu `MainForm.cs`. |
| `UpdateCheck.cs` | Sprawdza w tle przy starcie, czy na GitHubie jest nowsza wersja (cisza przy braku internetu/błędzie). Wzorzec 1:1 z `Radius Dimension Mover`. |
| `TeklaWindowFocus.cs` | Po realnym usunięciu przełącza fokus Windows na główne okno Tekla Structures (Win32 `SetForegroundWindow` — Open API nie ma metody do tego), żeby Ctrl+Z od razu trafił tam, gdzie ma. |
| `installer/setup.iss`, `fetch-dependencies.ps1`, `TeklaEULA.txt` | Instalator Inno Setup — nie dołącza bibliotek Tekla (zabrania EULA Trimble), dociąga je z NuGet po instalacji na komputerze użytkownika. |

`Inspector.cs` (tymczasowy skaner kandydatów RO po całym modelu, użyty
jednorazowo do znalezienia drugiego rysunku testowego) **usunięty po v0.2.0**
— patrz git historia, jeśli trzeba znaleźć kolejnego kandydata na innym
modelu.

## Przepływ sterowania — ścieżka GUI

```
Program.Main (bez argumentów)
  → Application.Run(new MainForm())
    → RunButton_Click
      → new DrawingHandler(); GetConnectionStatus()
      → dh.GetActiveDrawing()
      → RoAxisDimensionService.RemoveRedundantAxisDimensions(drawing, Log, dryRun: true)
      → TeklaWindowFocus.BringToFront(Log)
```

## Przepływ sterowania — ścieżka konsolowa (diagnostyka)

```
Program.Main --diag-active
  → DiagRunner.RunOnActiveDrawing()
    → new DrawingHandler(); GetConnectionStatus()
    → dh.GetActiveDrawing()
    → RunOn(drawing, Console.WriteLine)
      → RoAxisDimensionService.RemoveRedundantAxisDimensions(drawing, log, dryRun: true)  ← ZAWSZE true

Program.Main --diag-mark "[Mark]"
  → DiagRunner.RunOnMark(mark)
    → dh.GetDrawings() → szuka po Mark
    → dh.SetActiveDrawing(d, true)   ← otwiera na ekranie (showDrawing=true)
    → RunOn(d, Console.WriteLine)
```

Obie ścieżki konsolowe **nigdy** nie kasują — `dryRun: true` jest przekazane
na sztywno w `DiagRunner.RunOn`, bez opcji z linii poleceń, żeby to zmienić.
To jedyny sposób, żeby automatyzacja (w tym Claude Code i inne narzędzia AI)
mogła sprawdzić regułę bez klikania w przycisk `MainForm` — GUI Tekli nie da
się sterować z zewnątrz, a `MainForm` nie ma trybu wsadowego.

## Wynik operacji

`RemoveRedundantAxisDimensions` zwraca `Result { ViewsChecked, RemovedCount }`.
`RemovedCount` liczy się tak samo w dry-run jak i w realnym uruchomieniu —
różnica jest tylko w tym, czy `StraightDimension.Delete()` faktycznie się
wykonuje i czy `drawing.CommitChanges()` jest wywoływane na końcu. Zobacz
[Regula i algorytm](2-Regula-i-Algorytm) po pełny opis, co dokładnie się
liczy jako "do usunięcia".
