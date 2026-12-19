# CLAUDE.md — stagestats-releases

## Co to jest

To **nie jest kod aplikacji**. To publiczne repo, które służy tylko do
**wydawania gotowych wersji StageStats** (pliki do pobrania + automatyczne
aktualizacje).

- **StageStats** to aplikacja na komputer (macOS + Windows) dla realizatorów
  dźwięku na scenie (podgląd mikrofonów, RTA, LUFS itd.).
- Kod źródłowy aplikacji jest **w innym miejscu** (nie w tym repo). Jeśli
  zadanie dotyczy zmiany w aplikacji — trzeba pracować na tamtym projekcie,
  nie tutaj.
- W gicie jest tylko `README.md` (i ten plik). Wszystko ważne siedzi w
  **GitHub Releases** tego repo, nie w plikach.

## Technologia (to, co widać w wydanych plikach)

- Aplikacja jest zbudowana w **Electronie** (w paczce na Maca jest
  `Electron Framework.framework` i `app.asar`).
- Automatyczne aktualizacje na Macu: **Squirrel.Mac** (wbudowany
  `autoUpdater` Electrona) czyta plik `update-mac.json` z wydania.
- Wersja na Windows zawiera dodatkowo `resources/ss-capture.exe`.
- Build na Maca jest podpisywany i notaryzowany po stronie projektu
  z kodem — w tym repo nie ma żadnych certyfikatów ani skryptów budujących.

## Jak wygląda jedno wydanie

Każda wersja to osobny GitHub Release:

| Element | Wzór | Przykład |
|---|---|---|
| Tag | `vX.Y.Z` (małe `v`) | `v3.2.4` |
| Tytuł | `StageStats X.Y.Z` | `StageStats 3.2.4` |
| Instalator Mac | `StageStats-X.Y.Z.dmg` | `StageStats-3.2.4.dmg` |
| Paczka Mac do aktualizacji | `StageStats-X.Y.Z-mac.zip` | `StageStats-3.2.4-mac.zip` |
| Windows | `StageStats-X.Y.Z-Windows.zip` | `StageStats-3.2.4-Windows.zip` |
| Plik aktualizacji Mac | `update-mac.json` | — |

Zawartość `update-mac.json` (format Squirrel.Mac „JSON”):

```json
{
  "currentRelease": "3.2.4",
  "releases": [
    { "version": "3.2.4", "updateTo": { "version": "3.2.4", "pub_date": "2026-11-21T15:51:58Z", "notes": "StageStats 3.2.4", "name": "StageStats 3.2.4",
      "url": "https://github.com/PawelekNP/stagestats-releases/releases/download/v3.2.4/StageStats-3.2.4-mac.zip" } }
  ]
}
```

Numer wersji musi być **taki sam** w tagu, nazwach plików, `currentRelease`,
`version` i w adresie `url`.

## Jak „uruchomić” / wydać nową wersję

Tu nie ma czego uruchamiać (brak `package.json`, brak testów). Wydanie robi się
tak:

1. Zbuduj aplikację w projekcie z kodem (Mac: `.dmg` + `-mac.zip`, Windows: `.zip`).
2. Przygotuj `update-mac.json` z nowym numerem wersji i adresem do nowego `-mac.zip`.
3. Utwórz release (przez stronę GitHuba albo `gh`):

```bash
gh release create v3.2.5 --repo PawelekNP/stagestats-releases --title "StageStats 3.2.5" --notes "StageStats 3.2.5" StageStats-3.2.5.dmg StageStats-3.2.5-mac.zip StageStats-3.2.5-Windows.zip update-mac.json
```

4. Sprawdź, że release jest oznaczony jako **Latest** i że link z `url`
   w `update-mac.json` się pobiera.

Wersja testowa (beta): dodaj `--prerelease`. Taki release nie staje się
„Latest”, więc zwykli użytkownicy prawdopodobnie nie dostaną go jako aktualizacji
(zależy od tego, skąd aplikacja czyta `update-mac.json` — sprawdź w kodzie
aplikacji).

## Czego NIE ruszać

- **Nie kasuj i nie zmieniaj istniejących release'ów ani tagów.** Zainstalowane
  aplikacje pobierają aktualizacje z tych adresów — zmiana nazwy pliku, tagu
  albo usunięcie release'u psuje aktualizacje u ludzi.
- **Nie zmieniaj wzoru nazw plików ani formatu `update-mac.json`** bez zmiany
  w kodzie aplikacji (updater oczekuje dokładnie takich nazw).
- **Nie wrzucaj buildów (`.dmg`, `.zip`, `.app`, `.exe`) do gita** — tylko jako
  załączniki do release'u.
- **Repo jest publiczne**: żadnych kluczy, certyfikatów, haseł, plików `.p8`/`.p12`,
  adresów IP ani danych prywatnych — ani w plikach, ani w opisach release'ów.
- Tag `V1.0.1` (wielkie `V`) to stary duplikat bez release'u — zostaw go.
- Nie wypychaj nic bezpośrednio na `main` bez zgody właściciela.

## Dla Claude

- Właściciel jest początkujący — tłumacz po polsku, prosto, krok po kroku.
- Przed jakąkolwiek zmianą w release'ach (tworzenie, edycja, usuwanie) — zapytaj.
