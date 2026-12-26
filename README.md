# DIPOL TV

Darmowa, statyczna strona do sprawdzania programu TV na podstawie pliku XMLTV.

## Jak uruchomić
1. Wgraj `index.html` do publicznego repozytorium GitHub.
2. Włącz GitHub Pages w ustawieniach repozytorium (Settings → Pages → Deploy from a branch → main → /root).
3. Otwórz opublikowaną stronę.
4. Wybierz pobrany plik `pl.xml` w sekcji „Dane programu TV” i kliknij „Wczytaj plik”.
5. Wpisz numer kanału DIPOL, np. 301, i kliknij „SPRAWDŹ”.

Strona próbuje też pobrać XML automatycznie z `https://epg.ovh/pl.xml`. Jeśli przeglądarka zablokuje pobieranie z powodu CORS, użyj przycisku wyboru pliku.

## Mapowanie
Format: `numer_DIPOL=identyfikator_kanału_XML`, po jednym wpisie w wierszu.
Identyfikatory muszą być dokładnie takie jak atrybut `id` w elemencie `<channel>` w pliku XMLTV. Wstępnie dodane wpisy dopasowano do kanałów widocznych na zdjęciu użytkownika i do identyfikatorów znalezionych w jego pliku XMLTV.

Uwaga: kanał 306 (2x2TV) nie został znaleziony w dostarczonym XMLTV, więc nie ma dla niego danych z tego źródła.
