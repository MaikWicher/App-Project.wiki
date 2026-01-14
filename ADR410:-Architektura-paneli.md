# ADR 410: Architektura paneli aplikacji analitycznej

## ID

ADR-410

## Data

2025-11-25

## Wersja

1.0

## Autorzy

Grzegorz Piotrowski

## Rodzic

[ADR400-AppInterface.md](./ADR400-AppInterface.md)

## Stanowisko

Uszczegółowienie architektury paneli interfejsu użytkownika aplikacji analitycznej, określenie układu, proporcji, mechanizmu zakładek oraz nawigacji ikonowej.

## Kontekst

ADR400 definiuje ogólną architekturę interfejsu użytkownika w stylu Visual Studio z panelami: głównym, lewym, prawym i dolnym. Niniejszy dokument uszczegóławia:

- Przypisanie funkcjonalności do konkretnych paneli
- Mechanizm zakładek (tabs) w panelach
- Nawigację poprzez ikony rozwijające sekcje
- Proporcje i możliwość personalizacji układu

## Decyzja

### Układ głównych paneli

Aplikacja wykorzystuje układ z **dwoma głównymi obszarami roboczymi**:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                            RIBBON MENU                                   │
├────────┬────────────────────────────────────────────────────────────────┤
│        │                                                                 │
│  SIDE  │                    PANEL GŁÓWNY (60%)                          │
│  BAR   │              [Zakładka 1] [Zakładka 2] [+]                     │
│        │  ┌─────────────────────────────────────────────────────────┐   │
│ [Icon] │  │                                                         │   │
│ [Icon] │  │              WYKRESY / GRAFY / WIZUALIZACJE             │   │
│ [Icon] │  │                                                         │   │
│ [Icon] │  │                                                         │   │
│ [Icon] │  └─────────────────────────────────────────────────────────┘   │
│        ├─ ─ ─ ─ ─ ─ ─ ─ ─ ─ SPLITTER (resizable) ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┤
│        │                                                                 │
│        │                    PANEL DOLNY (40%)                           │
│        │              [Zakładka A] [Zakładka B] [+]                     │
│        │  ┌─────────────────────────────────────────────────────────┐   │
│        │  │                                                         │   │
│        │  │              TABELE DANYCH / LOGI / STATYSTYKI          │   │
│        │  │                                                         │   │
│        │  └─────────────────────────────────────────────────────────┘   │
├────────┴────────────────────────────────────────────────────────────────┤
│                            STATUS BAR                                    │
└─────────────────────────────────────────────────────────────────────────┘
```

### Panel Główny (górny)

**Przeznaczenie**: Wizualizacje danych - wykresy, grafy, dashboardy

**Zawartość zakładek**:

- Wykresy (liniowe, słupkowe, kołowe, przepływowe, giełdowe)
- Grafy interaktywne (Cytoscape.js) - zgodnie z ADR300
- Dashboardy analityczne
- Widoki porównawcze

**Domyślna proporcja**: 60% dostępnej wysokości obszaru roboczego

### Panel Dolny

**Przeznaczenie**: Dane tabelaryczne, logi, statystyki

**Zawartość zakładek**:

- Tabele danych z pełną funkcjonalnością (wyszukiwanie, sortowanie, grupowanie, filtrowanie)
- Logi systemowe
- Statystyki wydajności
- Wyniki zapytań SQL
- Historia operacji

**Domyślna proporcja**: 40% dostępnej wysokości obszaru roboczego

### Side Bar (pasek boczny z ikonami)

**Lokalizacja**: Lewa strona ekranu, pionowy pasek ikon

**Funkcja**: Rozwijanie/zwijanie sekcji kontekstowych

| Ikona | Sekcja | Opis |
|-------|--------|------|
| 📁 | Explorer | Przegląd źródeł danych, plików, połączeń |
| 🔍 | Wyszukiwanie | Globalne wyszukiwanie w danych |
| 🎛️ | Filtry | Panel filtrów i kategorii |
| 📊 | Analiza | Narzędzia analityczne, agregacje |
| ⚙️ | Ustawienia | Konfiguracja wizualizacji i aplikacji |
| 📜 | Historia | Historia operacji i ostatnie pliki |

**Zachowanie**:

- Kliknięcie ikony rozwija panel boczny z odpowiednią sekcją
- Ponowne kliknięcie tej samej ikony zwija panel
- Kliknięcie innej ikony przełącza sekcję
- Panel boczny może być przypięty (pinned) lub auto-ukrywany

### Mechanizm zakładek (Tabs)

#### Panel Główny - Zakładki wizualizacji

```typescript
interface VisualizationTab {
  id: string;
  title: string;
  type: 'chart' | 'graph' | 'dashboard' | 'comparison';
  icon: IconType;
  content: VisualizationContent;
  isDirty: boolean;      // Niezapisane zmiany
  isClosable: boolean;   // Czy można zamknąć
  isPinned: boolean;     // Czy przypięta
}
```

**Funkcjonalności**:

- Dodawanie nowych zakładek (przycisk `[+]`)
- Zamykanie zakładek (przycisk `[×]` na zakładce)
- Przeciąganie zakładek (zmiana kolejności)
- Przypinanie zakładek (zapobiega przypadkowemu zamknięciu)
- Podgląd zakładki przy najechaniu (tooltip z miniaturą)

#### Panel Dolny - Zakładki danych

```typescript
interface DataTab {
  id: string;
  title: string;
  type: 'table' | 'log' | 'stats' | 'query' | 'history';
  icon: IconType;
  dataSource: DataSource;
  filters: FilterSet;
  sorting: SortConfig;
  isDirty: boolean;
  isClosable: boolean;
}
```

**Funkcjonalności**:

- Wielokrotne otwarcie tej samej tabeli z różnymi filtrami
- Synchronizacja z panelem głównym (opcjonalna)
- Eksport danych z aktywnej zakładki

### Proporcje i personalizacja

#### Domyślne proporcje

| Element | Proporcja | Uwagi |
|---------|-----------|-------|
| Side Bar | 48px (stała szerokość) | Tylko ikony |
| Panel boczny (rozwinięty) | 250-400px | Resizable |
| Panel główny | 60% wysokości | Obszar wizualizacji |
| Panel dolny | 40% wysokości | Obszar tabel |
| Splitter | 4px | Obszar do przeciągania |

#### Personalizacja przez użytkownika

```typescript
interface PanelLayoutConfig {
  // Proporcje paneli (suma = 100)
  mainPanelRatio: number;      // Domyślnie: 60
  bottomPanelRatio: number;    // Domyślnie: 40
  
  // Szerokość panelu bocznego
  sidebarWidth: number;        // Domyślnie: 300px
  sidebarCollapsed: boolean;   // Domyślnie: false
  sidebarPinned: boolean;      // Domyślnie: true
  
  // Stan maksymalizacji
  maximizedPanel: 'none' | 'main' | 'bottom';
  
  // Zapamiętane zakładki
  mainPanelTabs: TabState[];
  bottomPanelTabs: TabState[];
  activeMainTab: string;
  activeBottomTab: string;
}
```

**Przechowywanie konfiguracji**:

- Konfiguracja zapisywana w `userData` Electron (zgodnie z ADR500)
- Ścieżka: `%APPDATA%/AplikacjaAnalityczna/user-preferences.json`
- Automatyczny zapis przy zmianie układu
- Przywracanie przy starcie aplikacji

### Maksymalizacja paneli

**Sposoby maksymalizacji**:

1. Podwójne kliknięcie na nagłówku panelu
2. Przycisk maksymalizacji w nagłówku panelu
3. Skrót klawiaturowy (np. `Ctrl+Shift+M` dla głównego, `Ctrl+Shift+B` dla dolnego)

**Zachowanie przy maksymalizacji**:

- Zmaksymalizowany panel zajmuje 100% dostępnej przestrzeni
- Drugi panel jest ukryty (nie zniszczony - zachowuje stan)
- Ponowne podwójne kliknięcie / przycisk przywraca poprzedni układ
- Wskaźnik wizualny informujący o trybie maksymalizacji

```typescript
interface MaximizationState {
  isMaximized: boolean;
  maximizedPanel: 'main' | 'bottom';
  previousRatio: { main: number; bottom: number };
}
```

### Synchronizacja między panelami

**Tryby synchronizacji**:

1. **Brak synchronizacji** (domyślnie)
   - Panele działają niezależnie

2. **Synchronizacja selekcji**
   - Wybór wiersza w tabeli (dolny) podświetla odpowiedni punkt na wykresie (główny)
   - Kliknięcie punktu na wykresie przewija tabelę do odpowiedniego wiersza

3. **Synchronizacja filtrów**
   - Filtry zastosowane w tabeli automatycznie aktualizują wykres
   - Selekcja zakresu na wykresie filtruje tabelę

```typescript
interface PanelSyncConfig {
  syncMode: 'none' | 'selection' | 'filter' | 'full';
  linkedTabs: Array<{ mainTabId: string; bottomTabId: string }>;
}
```

## Konsekwencje

### Korzyści

1. **Intuicyjny układ** - Separacja wizualizacji (górny) od danych surowych (dolny) odpowiada naturalnemu przepływowi pracy analityka
2. **Elastyczność** - Użytkownik może dostosować proporcje do swoich potrzeb
3. **Zakładki** - Możliwość pracy z wieloma zestawami danych jednocześnie
4. **Nawigacja ikonowa** - Szybki dostęp do funkcji bez zajmowania miejsca na ekranie
5. **Personalizacja** - Zapamiętywanie preferencji zwiększa produktywność

### Ryzyka

1. **Złożoność implementacji** - Mechanizm zakładek z drag & drop wymaga starannej implementacji
2. **Zarządzanie stanem** - Synchronizacja między panelami może być skomplikowana
3. **Wydajność** - Wiele otwartych zakładek może obciążać pamięć

## Technologie implementacji

### FluentUI Components

| Komponent | Zastosowanie |
|-----------|--------------|
| `TabList` / `Tab` | Zakładki w panelach |
| `SplitButton` | Opcje w menu zakładek |
| `Toolbar` | Side Bar z ikonami |
| `Panel` | Rozwijane sekcje boczne |
| `Tooltip` | Podpowiedzi przy ikonach |

### Biblioteki pomocnicze

| Biblioteka | Zastosowanie |
|------------|--------------|
| `react-resizable-panels` | Resizable splitter między panelami |
| `@dnd-kit/core` | Drag & drop zakładek |
| `zustand` / `jotai` | Zarządzanie stanem paneli |

## Sugestie i pomysły na przyszłość

### Rozszerzenia funkcjonalne

1. **Multi-monitor** - Możliwość odłączenia zakładki do osobnego okna
2. **Layouts** - Predefiniowane układy paneli (np. "Analiza", "Raportowanie", "Eksploracja")
3. **Workspace** - Zapisywanie i przywracanie pełnego stanu workspace (wszystkie zakładki, filtry, pozycje)
4. **Split view** - Podział panelu głównego na dwie części (np. dwa wykresy obok siebie)
5. **Picture-in-Picture** - Mini podgląd zminimalizowanego panelu

### Usprawnienia UX

1. **Keyboard navigation** - Pełna obsługa klawiatury (Tab, Arrow keys, Enter)
2. **Focus indicators** - Wyraźne wskaźniki aktywnego elementu dla accessibility
3. **Animations** - Płynne animacje przy zmianie proporcji i maksymalizacji
4. **Contextual actions** - Menu kontekstowe na zakładkach (zamknij, zamknij inne, zamknij wszystkie)
5. **Tab overflow** - Dropdown z ukrytymi zakładkami gdy jest ich zbyt wiele

### Integracje

1. **Linked brushing** - Zaznaczenie na wykresie automatycznie filtruje tabelę i odwrotnie
2. **Cross-filtering** - Filtry z jednej zakładki mogą być stosowane do innych
3. **Shared selections** - Współdzielone selekcje między zakładkami

## Powiązane dokumenty

- [ADR400-AppInterface.md](./ADR400-AppInterface.md) - Główna architektura interfejsu
- [ADR200-FrontEnd.md](./ADR200-FrontEnd.md) - Architektura Frontend (React + FluentUI)
- [ADR300-grafy.md](./ADR300-grafy.md) - Biblioteka Cytoscape.js dla grafów
- [ADR500-DesktopApp.md](./ADR500-DesktopApp.md) - Framework Electron (przechowywanie konfiguracji)
