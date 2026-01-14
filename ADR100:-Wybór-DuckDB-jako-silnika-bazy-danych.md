# ADR100: Wybór DuckDB jako silnika bazy danych

## ID
ADR-001

## Data
2023-10-01

## Autorzy
Grzegorz Piotrowski

## Stanowisko
Wybór silnika bazy danych dla aplikacji do analizy danych

## Kontekst
Aplikacja wymaga szybkiego i efektywnego silnika bazodanowego do przetwarzania dużych zbiorów danych, zarówno statystycznych jak i grafowych. Przewidywane obciążenie aplikacji wymaga szybkich operacji czasu rzeczywistego oraz skalowalności.

## Decyzja
Zdecydowanie wybraliśmy DuckDB jako silnik bazy danych, ze względu na jego lekką architekturę, szybkie operacje I/O i obsługę dużych zbiorów danych. DuckDB jest również dobrze znanym i cenionym rozwiązaniem w środowisku analizy danych dzięki swoim unikalnym cechom, takim jak:
- Wysoka wydajność dzięki pamięci RAM
- Obsługa dużych zbiorów danych w jednym pliku
- Integracja z popularnymi językami programowania (Python, Rust)

## Konsekwencje
1. **Korzyści**: 
   - Szybkie przetwarzanie dużych zbiorów danych dzięki pamięci RAM i efektywnemu magazynowaniu.
   - Prosta konfiguracja i łatwe wdrożenie.
   - Obsługa zaawansowanych funkcji analizy danych, takich jak agregacje czasowe i przestrzenne.

2. **Ryzyka**: 
   - Potencjalna ograniczona obsługa zapytań ze względu na lekką architekturę.

## Alternatywy
- **SQLite**: Mniej skalowalny i mniej wydajny niż DuckDB, ale łatwiejszy w integracji z aplikacjami.
- **PostgreSQL**: Bardziej zaawansowany, ale również bardziej złożony do wdrożenia i utrzymania.

## Przyszłe prace
1. Dalsze testy wydajnościowe w celu ustalenia granic skalowalności.
2. Rozszerzenie funkcjonalności aplikacji o zaawansowane analizy grafowe.
3. Ulepszenie dokumentacji i narzędzi do wspomagania użytkowników przejścia na DuckDB.