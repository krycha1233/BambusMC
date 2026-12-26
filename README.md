# DIPOL TV – program telewizyjny

Strona pokazuje aktualny program i ramówkę kanałów DIPOL na podstawie pliku XMLTV.

## Pliki
- `index.html` – cała strona i jej wygląd.
- `pl.xml.gz` – dane programu TV.
- `README.md` – ta instrukcja.

## Jak uruchomić na GitHub Pages
1. Rozpakuj ZIP.
2. Wgraj `index.html`, `pl.xml.gz` i `README.md` do głównego katalogu repozytorium GitHub.
3. Włącz GitHub Pages w ustawieniach repozytorium, jeśli jeszcze nie jest włączone.
4. Otwórz adres swojej strony.

## Jak działa strona
- Na ekranie głównym można wpisać numer kanału i kliknąć **SZUKAJ**.
- Przycisk **LISTA** w nagłówku przełącza na osobny ekran „Wybierz kanał”.
- Kanały są pokazane w dwóch kolumnach jako kafelki, również na telefonie.
- Kliknięcie kafelka wraca do ekranu głównego i pokazuje program wybranego kanału.
- Przycisk **Wróć** wraca z listy do ekranu głównego.
- Przy wybranym kanale można rozwinąć ramówkę na najbliższe 24 godziny.
- Mapowanie numerów jest wbudowane; ustawienia zaawansowane są schowane na dole ekranu głównego.
- Dane programu są automatycznie pobierane z `pl.xml.gz`, który musi znajdować się obok `index.html`.

## Ważne
Automatyczne rozpakowanie pliku GZIP wymaga przeglądarki obsługującej `DecompressionStream` (np. aktualny Chrome lub Edge). Dostępność programu zależy od zawartości i aktualności pliku XMLTV. Nie każdy kanał musi mieć dane w źródle.
