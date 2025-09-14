# Snake (Vue 3 + TypeScript + Vite)

Klasyczna gra Snake zaimplementowana w Vue 3 z użyciem `<script setup>` i TypeScript.

## Uruchomienie

1. Zainstaluj zależności (pierwsze uruchomienie):
	```bash
	npm install
	```
2. Start serwera developerskiego:
	```bash
	npm run dev
	```
3. Otwórz adres z terminala (domyślnie `http://localhost:5173`).

## Sterowanie

* Strzałki lub WASD – zmiana kierunku
* Spacja – pauza / wznowienie
* Enter – restart po przegranej

## Zasady

Zjadaj jedzenie aby wydłużać węża. Prędkość delikatnie rośnie z każdą zdobyczą. Koniec gry następuje przy zderzeniu ze ścianą lub samym sobą. Najlepszy wynik (High Score) zapisywany jest w `localStorage` przeglądarki.

## Struktura komponentu

Główny komponent gry znajduje się w `src/components/SnakeGame.vue` i wykorzystuje element `<canvas>` do renderowania. Rozmiar pola skaluje się responsywnie do okna przeglądarki.
