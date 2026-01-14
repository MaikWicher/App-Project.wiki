# ADR400: Architektura interfejsu użytkownika dla aplikacji ekspertowej do analizy danych wielowymiarowych

## ID
ADR-004

## Data
2023-10-05

## Autorzy
Grzegorz Piotrowski

## Stanowisko
Określenie szczegółowych założeń interfejsu użytkownika aplikacji analitycznej, która bazuje na interfejsie Visual Studio, z funkcjonalnościami do wyświetlania danych w formie tabelarycznej, wykresów oraz edytowalnych grafów.

## Kontekst
Aplikacja analityczna ma być przeznaczona dla ekspertów w dziedzinie analizy danych i musi zapewnić intuicyjne, funkcjonalne środowisko pracy. Interfejs użytkownika ma być inspirowany Visual Studio, z możliwością pracy z różnymi typami danych:

* Dane tabelaryczne z pełną funkcjonalnością (wyszukiwanie, sortowanie, grupowanie, filtrowanie)
* Wizualizacje wykresów (liniowe, słupkowe, kolumnowe, kołowe, przepływowe)
* Edytowalne grafy (zgodnie z założeniami ADR003)

## Decyzja
Zdecydowanie wybraliśmy architekturę interfejsu użytkownika opartą na Visual Studio-like, zgodnie z ADR002, z dodatkowymi funkcjonalnościami dla edytowalnych grafów zgodnie z ADR003. Interfejs będzie zawierał:

* Panel główny do wyświetlania danych i wyników analiz
* Panel lewy do zarządzania danymi, filtrami i kategoriami
* Panel prawy do szczegółowych analiz i ustawień
* Panel dolny do wyświetlania statystyk, logów i komunikatów
* Menu ribbon do szybkiego dostępu do funkcji analizy danych
* Obsługę wszystkich typów wizualizacji danych

## Konsekwencje
1. **Korzyści**:
   - Znany i dobrze wspierany framework React zapewnia stabilność i dużą społeczność.
   - TypeScript zapewnia bezpieczeństwo typów i lepszą dokumentację kodu.
   - FluentUI oferuje komponenty zgodne z najnowszymi standardami UI/UX.
   - Architektura VSCode-like zapewnia znajomość interfejsu dla programistów i analityków.
   - Menu ribbon umożliwia szybki dostęp do funkcji bez konieczności przemieszczania się po wielu menu.
   - Kompletna obsługa danych tabelarycznych, wykresów i grafów w jednym środowisku.

2. **Ryzyka**:
   - Wymaga głębszej wiedzy od programistów w zakresie React i TypeScript.
   - Złożoność implementacji interaktywnych komponentów grafowych może zwiększyć czas developmentu.
   - Potencjalne problemy z wydajnością przy pracy z bardzo dużymi zbiorami danych.
   - Konieczność integracji wielu bibliotek (tabelarycznych, wykresów, grafów).

## Alternatywy
- **Inne biblioteki UI**: Możliwe, że inne biblioteki (np. Material UI, Ant Design) mogą być użyteczne, ale FluentUI zapewnia lepszą integrację z Microsoft Office-like interfejsem.
- **Własna implementacja UI**: Niezalecane ze względu na koszt czasowy i potencjalne braki w funkcjonalności oraz zgodności z nowoczesnymi standardami UI.

## Wymagania funkcjonalne interfejsu
1. Panel główny
* Wizualizacje wykresów (liniowe, słupkowe, kolumnowe, kołowe, przepływowe)
* Obsługa edytowalnych grafów (zgodnie z ADR003)
* Możliwość przełączania między różnymi typami wizualizacji
* Płynna nawigacja między różnymi widokami danych

2. Panel lewy
* Zarządzanie danymi (dodawanie, usuwanie, edycja)
* Filtry i kategorie danych
* Przegląd dostępnych zestawów danych
* Ustawienia analizy danych
* Historia ostatnich operacji

3. Panel prawy
* Szczegółowe analizy danych
* Ustawienia wizualizacji
* Edycja grafów (zgodnie z ADR003)
* Narzędzia do agregacji danych
* Konfiguracja wykresów i tabel

4. Panel dolny
* Wyświetlanie danych w formie tabelarycznej z pełną funkcjonalnością
* Statystyki działania aplikacji
* Logi i komunikaty systemowe
* Status połączeń z bazą danych
* Informacje o wydajności
* Przegląd błędów i ostrzeżeń

5. Menu ribbon
* Szybki dostęp do funkcji analizy danych
* Narzędzia do edycji danych
* Opcje eksportu wyników
* Ustawienia aplikacji
* Narzędzia do zarządzania grafami

### Wymagania funkcjonalne tabelaryczne
1. Wyszukiwanie
* Wyszukiwanie w czasie rzeczywistym w każdej kolumnie
* Wyszukiwanie wielokrotne (wiele kryteriów)
* Wyszukiwanie w wielu tabelach jednocześnie
* Wyszukiwanie z wykorzystaniem wyrażeń regularnych
2. Sortowanie
* Sortowanie rosnące i malejące
* Sortowanie wielokrotne (wiele kolumn)
* Sortowanie niestandardowe
* Sortowanie po przeliczonych wartościach
3. Zmiana kolejności kolumn
* Przeciąganie kolumn do zmiany kolejności
* Resetowanie kolejności do domyślnej
* Zapisywanie preferencji użytkownika
* Wizualizacja zmienionej kolejności
4. Grupowanie
* Grupowanie po jednej lub wielu kolumnach
* Rozwijanie i zwijanie grup
* Grupowanie z agregacją danych
* Wizualizacja grup w formie drzewa
5. Filtrowanie
* Filtracja po jednej lub wielu kolumnach
* Filtracja warunkowa (większe niż, mniejsze niż, równe)
* Filtracja wielokrotna
* Zapisywanie filtrów jako zestawów

### Wymagania funkcjonalne wykresów
1. Typy wykresów
* Wykresy liniowe
* Wykresy słupkowe
* Wykresy kolumnowe
* Wykresy kołowe (pie charts)
* Wykresy przepływowe (flow charts)
* Wykresy gwiazdowe (star charts)
* Wykresy statystyczne
* Wykresy giełdowe (candlestick charts)
2. Interaktywność
* Możliwość zoomowania i przesuwania
* Podgląd wartości przy najechaniu kursorem
* Możliwość edycji danych z wykresu
* Przełączanie między różnymi typami wykresów
* Animacje przejść między widokami

###Wymagania funkcjonalne grafów (zgodnie z ADR003)
1. Obsługa dużych grafów
* Wyświetlanie grafów z ponad 100000 wierzchołków
* Efektywne zarządzanie pamięcią
* Strategie renderowania dla dużych danych
2. Interaktywność
* Edycja wierzchołków i krawędzi
* Przeciąganie wierzchołków
* Zdarzenia interaktywne (kliknięcia, hover)
* Możliwość przeliczania wartości krawędzi i wierzchołków
3. Wizualizacja
* Różne style wizualizacji grafów
* Stylowanie wierzchołków i krawędzi
* Animacje i efekty wizualne
* Możliwość skalowania grafów
4. Agregacja danych
* Funkcje agregujące dla danych grafów
* Filtrowanie danych grafów
* Grupowanie wierzchołków i krawędzi

### Możliwe technologie i biblioteki
1. Biblioteki tabelaryczne
* React Table (ADR002)
* MUI Data Grid (ADR002)
2. Biblioteki wykresów
* Recharts (ADR002)
* Nivo (ADR002)
* Victory (ADR002)
3. Biblioteki grafów
* Cytoscape.js (ADR003)
4. Interfejs użytkownika
* FluentUI (ADR002)
* React + TypeScript

## Integracja systemów
1. Komunikacja z backendem
* API RESTful do komunikacji z bazą danych
* Obsługa asynchronicznych operacji
* Obsługa błędów i logów
2. Zarządzanie danymi
* Import danych z różnych źródeł
* Eksport wyników w różnych formatach
* Zarządzanie sesjami użytkownika
* Przechowywanie ustawień aplikacji



## Przyszłe prace
1. Dokładne określenie wymagań dotyczących komponentów FluentUI, które będą używane w aplikacji.
2. Ulepszenie dokumentacji i narzędzi developerów, aby ułatwić integrację i rozwijanie aplikacji.
3. Testowanie wydajnościowe i dostosowane pod kątem testów jednostkowych oraz akceptacyjnych dla nowo powstałej architektury.
4. Implementacja specyficznych komponentów do analizy danych wielowymiarowych.
5. Integracja z bibliotekami grafowymi (np. Cytoscape.js) do obsługi analiz grafowych.
6. Implementacja funkcji eksportu wyników w różnych formatach.

## Wymagania funkcjonalne interfejsu
1. **Panel główny** - do wyświetlania danych i wyników analiz
2. **Panel lewy** - do zarządzania danymi, filtrami i kategoriami
3. **Panel prawy** - do szczegółowych analiz i ustawień
4. **Panel dolny** - do wyświetlania statystyk, logów i komunikatów
5. **Menu ribbon** - szybki dostęp do funkcji analizy danych
6. **Wizualizacje** - wsparcie dla różnych typów wykresów i grafów
7. **Interaktywność** - możliwość edycji danych i analiz w czasie rzeczywistym

## Wymagania techniczne
1. **Kompatybilność** - aplikacja musi działać na najnowszych przeglądarkach
2. **Skalowalność** - obsługa dużych zbiorów danych
3. **Wydajność** - szybka reakcja na działania użytkownika
4. **Dostępność** - zgodność z zasadami dostępności WCAG
5. **Integracja** - możliwość integracji z zewnętrznymi systemami analizy danych

## Podsumowanie
Wybór architektury interfejsu użytkownika opartej na Visual Studio-like z funkcjonalnościami do pracy z danymi tabelarycznymi, wykresami i edytowalnymi grafami pozwala na stworzenie nowoczesnego, skalowalnego i intuicyjnego środowiska pracy dla ekspertów analitycznych. Architektura zapewnia zarówno funkcjonalność, jak i wygodę użytkowania, co jest kluczowe dla aplikacji analitycznej.

