# Harmony Lab

Trening harmonii diatonicznej, interwałów i słuchu funkcyjnego. Jedna strona HTML, działa offline jako PWA.

## Publikacja na GitHub Pages

1. Wrzuć zawartość tego folderu do repozytorium (pliki w katalogu głównym).
2. Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. Po minucie strona jest pod `https://<login>.github.io/<repo>/`.

## Instalacja na telefonie

- iPhone (Safari): Udostępnij → *Do ekranu początkowego*.
- Android (Chrome): menu ⋮ → *Dodaj do ekranu głównego* / *Zainstaluj aplikację*.

## Aktualizacja

Podmień `index.html` i podnieś stałą `VER` na początku skryptu (np. `0.7`). Service worker bierze wersję z adresu rejestracji (`sw.js?v=0.7`), więc telefony same pobiorą nową wersję. Opis zmian dopisz w `CHANGELOG.md`.

## Dane

Statystyki i ustawienia są w `localStorage` przeglądarki — osobno na każdym urządzeniu.
