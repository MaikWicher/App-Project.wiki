# ADR 420: Wielojęzyczność interfejsu użytkownika (i18n)

## ID

ADR-420

## Data

2025-11-25

## Wersja

1.0

## Autorzy

Grzegorz Piotrowski

## Rodzic

[ADR400-AppInterface.md](./ADR400-AppInterface.md)

## Stanowisko

Określenie architektury wielojęzyczności (internationalization - i18n) interfejsu użytkownika aplikacji analitycznej, mechanizmu przełączania języków oraz struktury słowników tłumaczeń.

## Kontekst

Aplikacja analityczna jest przeznaczona dla ekspertów z różnych krajów. Interfejs użytkownika musi być:

- Wielojęzyczny z możliwością łatwego dodawania nowych języków
- Oparty na słownikach (nie hardcoded)
- Zdolny do dynamicznego przełączania języka bez restartu aplikacji
- Automatycznie dostosowujący się do języka systemu operacyjnego

## Decyzja

### Architektura i18n

```text
┌─────────────────────────────────────────────────────────────────┐
│                      APLIKACJA                                   │
│  ┌───────────────────────────────────────────────────────────┐  │
│  │                   i18n Provider                            │  │
│  │  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │  │
│  │  │  Detector   │  │  Loader     │  │  Formatter  │        │  │
│  │  │  (OS lang)  │  │  (JSON)     │  │  (ICU)      │        │  │
│  │  └─────────────┘  └─────────────┘  └─────────────┘        │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                   │
│  ┌───────────────────────────▼───────────────────────────────┐  │
│  │                   Translation Store                        │  │
│  │  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐       │  │
│  │  │  pl.json │  │  en.json │  │  de.json │  │  es.json │  │  fr.json │    │  │
│  │  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └─────────┘       │  │
│  └───────────────────────────────────────────────────────────┘  │
│                              │                                   │
│  ┌───────────────────────────▼───────────────────────────────┐  │
│  │                   React Components                         │  │
│  │           useTranslation() / <Trans> / t()                 │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Zasada: Brak hardcoded tekstów

**Wymaganie bezwzględne**: Żaden tekst widoczny dla użytkownika nie może być zapisany bezpośrednio w kodzie komponentów.

```typescript
// ❌ ZABRONIONE - hardcoded text
<Button>Zapisz plik</Button>
<Label>Wprowadź nazwę:</Label>
const errorMsg = "Wystąpił błąd podczas zapisu";

// ✅ WYMAGANE - tekst ze słownika
<Button>{t('actions.saveFile')}</Button>
<Label>{t('labels.enterName')}</Label>
const errorMsg = t('errors.saveFailed');
```

### Struktura słowników

**Lokalizacja**: `src/renderer/locales/`

```text
src/renderer/locales/
├── pl/
│   ├── common.json       # Wspólne teksty (przyciski, etykiety)
│   ├── menu.json         # Menu ribbon i kontekstowe
│   ├── panels.json       # Panele (zgodnie z ADR410)
│   ├── tables.json       # Tabele danych
│   ├── charts.json       # Wykresy
│   ├── graphs.json       # Grafy (zgodnie z ADR300)
│   ├── errors.json       # Komunikaty błędów
│   └── settings.json     # Ustawienia aplikacji
├── en/
│   └── ... (ta sama struktura)
├── de/
│   └── ...
├── es/
│   └── ...
└── fr/
    └── ...
```

### Format słownika

**Format**: JSON z zagnieżdżoną strukturą i wsparciem dla ICU MessageFormat

```json
{
  "panels": {
    "main": {
      "title": "Panel główny",
      "tabs": {
        "chart": "Wykres",
        "graph": "Graf",
        "dashboard": "Dashboard"
      }
    },
    "bottom": {
      "title": "Panel danych",
      "tabs": {
        "table": "Tabela",
        "logs": "Logi",
        "stats": "Statystyki"
      }
    }
  },
  "actions": {
    "save": "Zapisz",
    "cancel": "Anuluj",
    "delete": "Usuń",
    "export": "Eksportuj"
  },
  "messages": {
    "rowsSelected": "{count, plural, =0 {Brak zaznaczonych wierszy} =1 {Zaznaczono 1 wiersz} few {Zaznaczono # wiersze} many {Zaznaczono # wierszy} other {Zaznaczono # wiersza}}",
    "lastModified": "Ostatnia modyfikacja: {date, date, medium}"
  }
}
```

### Wykrywanie języka systemu operacyjnego

**Mechanizm**: Electron dostarcza informację o języku systemu

```typescript
// Main process - wykrywanie języka OS
import { app } from 'electron';

function getSystemLanguage(): string {
  const locale = app.getLocale(); // np. "pl-PL", "en-US", "de-DE"
  const language = locale.split('-')[0]; // "pl", "en", "de"
  
  // Sprawdź czy język jest obsługiwany
  const supportedLanguages = ['pl', 'en', 'de', 'es', 'fr'];
  return supportedLanguages.includes(language) ? language : 'en';
}
```

**Hierarchia wyboru języka**:

1. Język zapisany w preferencjach użytkownika (jeśli istnieje)
2. Język systemu operacyjnego (jeśli obsługiwany)
3. Język domyślny: `en` (angielski)

### Przełączanie języka w runtime

**Wymaganie**: Zmiana języka bez restartu aplikacji

```typescript
interface LanguageConfig {
  currentLanguage: string;
  availableLanguages: Language[];
  defaultLanguage: string;
  fallbackLanguage: string;
}

interface Language {
  code: string;        // "pl", "en", "de"
  name: string;        // "Polski", "English", "Deutsch"
  nativeName: string;  // "Polski", "English", "Deutsch"
  icon?: string;       // Flaga lub ikona
  isComplete: boolean; // Czy wszystkie tłumaczenia są dostępne
}
```

**Proces przełączania**:

1. Użytkownik wybiera język w menu ustawień
2. Aplikacja ładuje nowy słownik (async)
3. i18n Provider aktualizuje kontekst
4. React automatycznie re-renderuje komponenty z nowymi tekstami
5. Preferencja jest zapisywana w konfiguracji użytkownika

```typescript
// Hook do zmiany języka
const useLanguage = () => {
  const { i18n } = useTranslation();
  
  const changeLanguage = async (languageCode: string) => {
    await i18n.changeLanguage(languageCode);
    await saveUserPreference('language', languageCode);
    // Komponenty automatycznie się odświeżą
  };
  
  return { 
    currentLanguage: i18n.language,
    changeLanguage,
    availableLanguages: getAvailableLanguages()
  };
};
```

### Menu wyboru języka

**Lokalizacja**: Ustawienia aplikacji (Side Bar → Ustawienia) oraz Ribbon Menu

```typescript
// Komponent wyboru języka
const LanguageSelector: React.FC = () => {
  const { currentLanguage, changeLanguage, availableLanguages } = useLanguage();
  
  return (
    <Dropdown
      selectedKey={currentLanguage}
      options={availableLanguages.map(lang => ({
        key: lang.code,
        text: lang.nativeName, // Zawsze w natywnym języku
        data: { icon: lang.icon }
      }))}
      onChange={(_, option) => changeLanguage(option.key)}
    />
  );
};
```

### Obsługiwane języki

| Kod | Język | Priorytet | Status |
|-----|-------|-----------|--------|
| `pl` | Polski | P0 | Główny |
| `en` | English | P0 | Fallback |
| `de` | Deutsch | P1 | Planowany |
| `es` | Español | P1 | Planowany |
| `fr` | Français | P1 | Planowany |

### Formatowanie lokalne

Oprócz tłumaczeń, aplikacja musi obsługiwać lokalne formaty:

| Element | Przykład PL | Przykład EN |
|---------|-------------|-------------|
| Data | 25.11.2025 | 11/25/2025 |
| Czas | 14:30 | 2:30 PM |
| Liczby | 1 234 567,89 | 1,234,567.89 |
| Waluta | 1 234,56 zł | $1,234.56 |
| Procenty | 12,5% | 12.5% |

```typescript
// Formatowanie z uwzględnieniem lokalizacji
const formatters = {
  date: (date: Date) => new Intl.DateTimeFormat(currentLocale).format(date),
  number: (num: number) => new Intl.NumberFormat(currentLocale).format(num),
  currency: (amount: number, currency: string) => 
    new Intl.NumberFormat(currentLocale, { style: 'currency', currency }).format(amount),
  percent: (value: number) => 
    new Intl.NumberFormat(currentLocale, { style: 'percent' }).format(value)
};
```

## Konsekwencje

### Korzyści

1. **Globalny zasięg** - Aplikacja dostępna dla użytkowników z różnych krajów
2. **Łatwa rozbudowa** - Dodanie nowego języka wymaga tylko utworzenia nowych plików JSON
3. **Brak restartu** - Użytkownik może zmieniać język w dowolnym momencie
4. **Automatyzacja** - Domyślny język dopasowany do systemu operacyjnego
5. **Spójność** - Centralne zarządzanie tekstami eliminuje niespójności

### Ryzyka

1. **Niekompletne tłumaczenia** - Nowe funkcje mogą mieć brakujące tłumaczenia
2. **Długość tekstów** - Różne języki mają różną długość tekstów (np. niemiecki jest dłuższy)
3. **Kierunek tekstu** - Przyszła obsługa języków RTL (arabski, hebrajski) wymaga dodatkowej pracy

### Mitygacja ryzyk

1. **Fallback**: Brakujące tłumaczenia wyświetlają tekst w języku angielskim
2. **Flexbox/Grid**: Layouty elastyczne dopasowujące się do długości tekstów
3. **Testy**: Automatyczne sprawdzanie kompletności tłumaczeń

## Technologie implementacji

### Biblioteka i18n

| Biblioteka | Uzasadnienie |
|------------|--------------|
| `react-i18next` | Najpopularniejsza, świetna integracja z React |
| `i18next` | Backend dla react-i18next |
| `i18next-http-backend` | Ładowanie słowników |
| `i18next-browser-languagedetector` | Wykrywanie języka (dla Electron) |

### Konfiguracja

```typescript
// src/renderer/i18n/config.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import Backend from 'i18next-http-backend';

i18n
  .use(Backend)
  .use(initReactI18next)
  .init({
    lng: detectedLanguage,
    fallbackLng: 'en',
    
    ns: ['common', 'menu', 'panels', 'tables', 'charts', 'graphs', 'errors', 'settings'],
    defaultNS: 'common',
    
    interpolation: {
      escapeValue: false, // React już escapuje
      format: (value, format, lng) => {
        if (format === 'date') return formatDate(value, lng);
        if (format === 'number') return formatNumber(value, lng);
        return value;
      }
    },
    
    backend: {
      loadPath: '/locales/{{lng}}/{{ns}}.json'
    },
    
    react: {
      useSuspense: true
    }
  });
```

## Wytyczne dla developerów

### Konwencje nazewnictwa kluczy

```text
namespace.category.element.state
```

**Przykłady**:

- `common.actions.save` - Przycisk "Zapisz"
- `panels.main.title` - Tytuł panelu głównego
- `errors.database.connectionFailed` - Błąd połączenia z bazą
- `menu.file.exportAs` - Menu Plik → Eksportuj jako

### Code Review Checklist

- [ ] Brak hardcoded tekstów w komponentach
- [ ] Klucze tłumaczeń są opisowe i zgodne z konwencją
- [ ] Nowe klucze dodane do wszystkich obsługiwanych języków
- [ ] Teksty z parametrami używają ICU MessageFormat
- [ ] Daty i liczby formatowane przez Intl API

## Powiązane dokumenty

- [ADR400-AppInterface.md](./ADR400-AppInterface.md) - Główna architektura interfejsu
- [ADR410-panele.md](./ADR410-panele.md) - Architektura paneli (zakładki do przetłumaczenia)
- [ADR500-DesktopApp.md](./ADR500-DesktopApp.md) - Electron (wykrywanie języka OS, przechowywanie preferencji)
