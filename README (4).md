# MC LEAK CHECK

Nowoczesna strona do wyszukiwania publicznych profili Minecraft Java Edition.

## Pliki
- `index.html` — struktura strony
- `style.css` — wygląd i układ responsywny
- `script.js` — wyszukiwanie profilu po nicku

## Funkcje
- Wyszukiwanie profilu Minecraft Java Edition po nicku.
- Wyświetlanie nicku i UUID.
- Podgląd avatara gracza.
- Czytelne komunikaty błędów i ładowania.
- Działa po kliknięciu przycisku lub naciśnięciu Enter.

## Bezpieczeństwo i ograniczenia
Strona nie wyszukuje ani nie ujawnia prywatnych adresów IP, haseł ani danych logowania.
Status wycieku jest oznaczony jako „Nie sprawdzono”, ponieważ projekt nie ma podłączonego
zaufanego źródła do takiego sprawdzania. Nie należy traktować braku wyniku jako dowodu,
że dane nigdy nie wyciekły.

## Uruchomienie lokalnie
Otwórz `index.html` w przeglądarce z dostępem do internetu.

## Publikacja na GitHub Pages
1. Wgraj wszystkie trzy pliki (`index.html`, `style.css`, `script.js`) do głównego folderu repozytorium.
2. Otwórz **Settings → Pages**.
3. Wybierz **Deploy from a branch**.
4. Wybierz gałąź `main` i folder `/ (root)`.
5. Kliknij **Save**.

Strona korzysta z publicznego endpointu profili Mojang i zewnętrznego serwisu avatarów.
Dostępność tych usług może się zmieniać.
