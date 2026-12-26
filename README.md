# DIPOL TV — program telewizyjny

Darmowa, statyczna strona internetowa do wyświetlania:
- numeru kanału,
- nazwy stacji,
- programu emitowanego teraz,
- godzin emisji,
- następnej audycji.

## Ważne: skąd strona bierze program?

Strona odczytuje ramówkę z pliku **XMLTV**. Nie pobiera automatycznie danych z operatora DIPOL i nie zawiera gotowej, potwierdzonej listy identyfikatorów kanałów DIPOL Siemiatycze. Trzeba wskazać legalne źródło XMLTV, które udostępnia kanały z Twojego pakietu.

Adres źródła musi być bezpośrednim adresem pliku XML/XMLTV i zezwalać na odczyt z innej domeny (CORS). Zwykły adres strony z programem TV nie jest adresem XMLTV. Jeśli dostawca blokuje CORS, strona GitHub Pages nie może pobrać danych bez dodatkowego serwera pośredniczącego.

## Jak uruchomić lokalnie?

1. Pobierz `index.html`.
2. Otwórz go w przeglądarce.
3. Rozwiń **Ustawienia ramówki (XMLTV)**.
4. Wklej adres pliku XMLTV.
5. Wpisz mapowanie numerów kanałów, np.:

   `1=tvp1.pl,2=tvp2.pl,3=tvp3.bialystok.pl`

   To tylko przykład składni — identyfikatory muszą być dokładnie takie, jak w Twoim pliku XMLTV.
6. Kliknij **Wczytaj ramówkę**. Możesz też zapisać ustawienia w przeglądarce.

## Jak opublikować za darmo na GitHub Pages?

1. Zaloguj się na https://github.com/
2. Utwórz nowe publiczne repozytorium, np. `dipol-tv`.
3. Wgraj do repozytorium plik `index.html` (README.md może zostać razem z nim).
4. Wejdź w **Settings → Pages**.
5. W sekcji **Build and deployment** wybierz **Deploy from a branch**.
6. Wybierz branch `main` i folder `/ (root)`, a następnie kliknij **Save**.
7. Po chwili GitHub pokaże adres strony.

## Numery kanałów

Numery ustawiasz samodzielnie zgodnie z kolejnością na swoim telewizorze. Nie zakładaj, że numeracja jest taka sama u wszystkich abonentów — może zależeć od dekodera, telewizora lub ustawień operatora.

## Prywatność

Adres XMLTV i mapowanie są zapisywane lokalnie w pamięci przeglądarki (`localStorage`). Nie wpisuj haseł ani danych logowania do ustawień.
