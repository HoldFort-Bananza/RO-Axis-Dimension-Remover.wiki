# 7. Budowanie i wydawanie

## Kompilacja

```
dotnet build RoAxisDimensionRemover.csproj -c Debug -p:Platform=x64
```

**`-p:Platform=x64` jest KONIECZNE.** Bez tego `dotnet build` ląduje w
`bin\Debug\net48` bez segmentu `x64`, co nie zgadza się ze ścieżką, jakiej
oczekuje `installer\setup.iss`.

Przed przebudowaniem: zamknij `RoAxisDimensionRemover.exe`
(`taskkill /F /IM RoAxisDimensionRemover.exe`), jeśli działa — inaczej build
się nie uda (`MSB3027`/`MSB3021`, zablokowany plik).

**Zweryfikuj, że build się udał, przed uruchomieniem.** Nieudany build
zostawia stary `.exe` — łatwo przetestować "poprawkę", która w
rzeczywistości nigdy się nie skompilowała.

**Zainstalowana kopia to nie zbudowana.** Instalator kładzie program w
`%LOCALAPPDATA%\Programs\RoAxisDimensionRemover\` — przebudowanie projektu
tego katalogu NIE aktualizuje. Do testowania świeżej zmiany używaj `.exe` z
`bin\x64\Debug\net48\` albo trybu konsolowego. (Na komputerze
deweloperskim skrót z pulpitu był 2026-09-23 przekierowany na
`bin\x64\Debug\net48\`; od 2026-09-29 znowu wskazuje na zainstalowaną kopię
v0.3.3 — stan lokalny, nie w repo.)

**Zbudowany `.exe`, `.exe.config` i `.pdb` są śledzone w git** (celowo,
wyjątki w `.gitignore`) — `setup.iss` czyta je z `bin`, żeby instalator dało
się zbudować na świeżym klonie. Przy wydaniu commitować świeży build razem z
podbiciem wersji.

## Instalator

Budowany lokalnie, dwa kroki:

1. `dotnet build -c Debug -p:Platform=x64` (jak wyżej)
2. `ISCC.exe installer\setup.iss` (Inno Setup 6,
   `%LOCALAPPDATA%\Programs\Inno Setup 6\ISCC.exe`)

Instalator **nie dołącza bibliotek Tekla** (EULA Trimble tego zabrania, a
repo jest publiczne) — `installer\fetch-dependencies.ps1` dociąga je z
nuget.org na komputerze użytkownika po instalacji. Gotowy `.exe` instalatora
trafia do GitHub Releases, nie do repo (`installer/output/` jest w
`.gitignore`).

## Wersjonowanie

Wersja w `RoAxisDimensionRemover.csproj` (`<Version>`), `installer/setup.iss`
(`MyAppVersion`) i tag na GitHubie **muszą się zgadzać** —
`UpdateCheck.cs` porównuje assembly version z tagiem najnowszego release.

**Podgląd paska „nowsza wersja” bez wydawania:** zbudować kopię z udawaną
niską wersją do osobnego katalogu — `dotnet build -c Debug -p:Platform=x64
-p:Version=0.0.1 -o <tmp>` — i uruchomić ją (potrzebny internet). `.csproj`
ani `bin/` w repo się nie zmieniają.

### Historia wydań

| Wersja | `dryRun` | Uwagi |
|---|---|---|
| v0.1.0 | `true` | Pre-release, dry-run-only |
| v0.2.0 | `false` | Pierwsze realne kasowanie, po bramie która okazała się niewystarczająca |
| v0.2.1 | `false` | Dodał `TeklaWindowFocus`. **Tu operator pierwszy raz zgłosił błąd** |
| v0.2.2 | `true` | Bezpieczny rollback |
| v0.2.3 | `false` | Po BŁĘDNYM zamknięciu PUŁAPKI 5 trzema "czystymi" testami, które w rzeczywistości niczego nie udowodniły — patrz [Historia wersji](3-Historia-Wersji) |
| v0.2.4 | `true` | Prawdziwa przyczyna PUŁAPKI 5 znaleziona — patrz [PUŁAPKA 5](4-Pulapka-5) |
| v0.3.0 | `false` | Reguła v6, wymiar wcięcia produkcyjny, filtr kąta, guard profilu RO |
| v0.3.1 | `false` | Guard `SinglePartDrawing` w kasowaniu i wstawianiu |
| v0.3.2 | `false` | Rozciąganie promienia do średnicy, porównanie wymiarów z kierunkiem, diagnostyka nie przeładowuje otwartego rysunku — **błąd: rozciąganie zjadało wymiar całkowitej długości** |
| v0.3.3 | `false` | Poprawka rozciągania (całkowita długość zostaje), styl wzorca z innego widoku |
| v0.3.4 (bieżąca) | `false` | Gięte rury pomijane (v0.3.3 kasowała na łukach dobre wymiary), diagnostyka widoku i kąta cięcia, porządki w kodzie bez zmiany reguł, poprawka nakładania się przycisków pod paskiem „nowsza wersja” |

Kolejność wydania: podbić `<Version>` i `MyAppVersion` → build → commit (z
binarkami) → PR `dev`→`release` → merge (człowiek) → tag `vX.Y.Z` na
`release` → `ISCC.exe installer\setup.iss` → release na GitHubie z
instalatorem (człowiek — `gh release create` blokuje klasyfikator auto mode).

**Wniosek: sama flaga pre-release na GitHubie NIE jest wiarygodnym sygnałem
bezpieczeństwa w tym repo.** v0.2.1 i v0.2.3 były pełnymi wydaniami z błędną
regułą. Nie ufaj tagowi — sprawdzaj `dryRun` w kodzie na branchu, z którego
faktycznie korzystasz.

## Gałęzie

- **`dev`** — domyślny branch repo, rozwojowy/WIP. Przy zmianie reguły
  `dryRun` wraca tu na `true`, dopóki nowa reguła nie przejdzie
  [bramy bezpieczeństwa](8-Brama-Bezpieczenstwa).
- **`release`** — ma trzymać tylko kod potwierdzony jako bezpieczny.

**Merge do `release` sam w sobie NIE jest potwierdzeniem bezpieczeństwa.**
W praktyce `dev` i `release` zwykle kończą z identyczną treścią po serii
pull requestów w obie strony (`dev`→`release` żeby promować,
`release`→`dev` żeby zsynchronizować historię po merge commicie z
GitHuba) — sprawdzaj `git diff origin/dev origin/release`, zamiast zgadywać,
czy się rozjechały. **To potrafi rozjechać się i wrócić do zgodności
wielokrotnie w ciągu jednego dnia — nigdy nie zgaduj stanu z opisu w tym
pliku ani z nazw branchy, zawsze sprawdź na żywo.**

Merge pull requestów na GitHubie robi człowiek (operator), nie asystent AI —
API do merge (także `gh pr merge`) jest tu świadomie nieużywane. Otwarcie
PR-a przez asystenta jest w porządku.

## `gh` (GitHub CLI)

Zainstalowany i zalogowany (konto `HoldFort-Bananza`, protokół HTTPS) —
preferowany sposób na operacje GitHubowe (`gh issue create`, `gh pr create`,
`gh pr view`) zamiast ręcznego REST API. Jeśli w danej sesji `gh` nie jest
jeszcze na `PATH` (np. świeżo zainstalowany), wywołaj pełną ścieżką
(`C:\Program Files\GitHub CLI\gh.exe`) albo sprawdź `which gh` w nowej
sesji terminala.

Starszy fallback, na wypadek gdyby `gh` przestał być zalogowany: REST API
przez token z `git credential fill`, trzymany w zmiennej powłoki (nigdy w
treści polecenia ani w logu, wyczyszczony po użyciu). Dłuższy opis
(np. treść issue/PR) składać w Pythonie i wysyłać przez
`--data-binary @plik.json` — wielolinijkowy tekst wprost w `-d` daje 400.

## Wiki

To repozytorium (`RO-Axis-Dimension-Remover.wiki`) jest OSOBNYM
repozytorium git od kodu — `git clone` z `.wiki.git` na końcu URL-a. Nie da
się zaktualizować wiki w tym samym commicie co kod. Aktualizuj ją **od razu
po** commicie w kodzie, żeby nie zostawić jej w tyle.

```
git clone https://github.com/HoldFort-Bananza/RO-Axis-Dimension-Remover.wiki.git
```

Strony to zwykłe pliki `.md` w katalogu głównym tego repo — nazwa pliku
(bez `.md`) to URL strony. `Home.md` to strona startowa, `_Sidebar.md`
steruje bocznym menu na każdej stronie.
