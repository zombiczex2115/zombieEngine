# ZombieEngine (v0.3)

Przeglądarkowy silnik gier 2D stworzony jako samodzielny plik webowy (`index.html`), pozwalający projektować poziomy, tworzyć grafikę i testować gry bezpośrednio w przeglądarce.

## Najważniejsze funkcje

* **Edytor sceny i wiele poziomów** – tworzenie i przełączanie poziomów, zarządzanie obiektami oraz portalami między poziomami.
* **System komponentów i zdarzeń** – konfiguracja właściwości obiektów, logiki zdarzeń oraz system cząsteczek.
* **Edytor sprite'ów 8×8** – rysowanie prostych grafik pikselowych bezpośrednio w edytorze.
* **Dźwięk Web Audio API** – odtwarzanie efektów dźwiękowych w przeglądarce.
* **Transpiler C99 i eksport** – generowanie kodu C99 oraz eksportowanie projektów.

## Uruchomienie przez GitHub Pages

1. Upewnij się, że główny plik silnika znajduje się w katalogu głównym repozytorium jako `index.html`.
2. Wejdź w **Settings** → **Pages** w repozytorium na GitHubie.
3. W sekcji **Build and deployment** wybierz gałąź `main` oraz katalog `/ (root)` i kliknij **Save**.
4. Po krótkiej chwili silnik będzie dostępny pod adresem `https://<twoja-nazwa-uzytkownika>.github.io/zombieEngine/`.
