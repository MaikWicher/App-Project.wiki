# ADR 500: Wybór technologii do uruchamiania aplikacji React+TypeScript jako klasycznej aplikacji Windows

## ID

ADR-005

## Data

2025-11-25

## Wersja

1.0

## Autorzy

Grzegorz Piotrowski

## Status

Proponowany

## Stanowisko

Określenie optymalnej technologii do pakowania i uruchamiania aplikacji React+TypeScript jako natywnej aplikacji desktopowej Windows, z zachowaniem pełnej funkcjonalności webowej i integracją z systemem operacyjnym.

## Kontekst

Aplikacja analityczna do analizy danych wielowymiarowych (zgodnie z ADR001-ADR004) jest budowana w technologii React+TypeScript z wykorzystaniem FluentUI. Istnieje potrzeba uruchomienia tej aplikacji jako samodzielnej aplikacji Windows (desktop app), która:

- Działa bez konieczności otwierania przeglądarki
- Integruje się z systemem operacyjnym (menu start, pasek zadań, ikona w zasobniku)
- Umożliwia dostęp do systemu plików użytkownika
- Działa offline (z lokalną bazą DuckDB)
- Zapewnia natywne wrażenia użytkownika (native look & feel)
- Obsługuje duże zbiory danych (zgodnie z wymaganiami ADR001)

### Wymagania funkcjonalne

1. **Instalacja**: Standardowy instalator Windows (MSI/EXE)
2. **Aktualizacje**: Mechanizm auto-update
3. **System plików**: Pełny dostęp do odczytu/zapisu plików lokalnych
4. **Wydajność**: Obsługa 100k+ węzłów grafów (ADR003)
5. **Integracja OS**: Skojarzenia plików, menu kontekstowe, powiadomienia
6. **Bezpieczeństwo**: Podpis cyfrowy, sandbox dla niebezpiecznych operacji

### Wymagania niefunkcjonalne

1. **Rozmiar instalatora**: < 150MB
2. **Zużycie RAM**: < 500MB w spoczynku
3. **Czas uruchomienia**: < 3 sekundy
4. **Kompatybilność**: Windows 10/11 (64-bit)

## Analizowane rozwiązania

### 1. Electron

### 2. Tauri

### 3. NW.js (node-webkit)

### 4. Progressive Web App (PWA)

### 5. WebView2 (Microsoft Edge)

---

## Rozwiązanie 1: Electron

### Opis

Electron to framework do budowania aplikacji desktopowych przy użyciu technologii webowych (HTML, CSS, JavaScript). Łączy Chromium (silnik renderujący) z Node.js (backend). Używany przez VS Code, Slack, Discord, Figma.

### Architektura

```text
┌─────────────────────────────────────────┐
│           Electron Application           │
├─────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────────┐ │
│  │   Main      │    │   Renderer      │ │
│  │   Process   │◄──►│   Process       │ │
│  │  (Node.js)  │    │  (Chromium)     │ │
│  └─────────────┘    └─────────────────┘ │
│         │                    │          │
│         ▼                    ▼          │
│  ┌─────────────┐    ┌─────────────────┐ │
│  │  DuckDB     │    │  React+TS App   │ │
│  │  File System│    │  FluentUI       │ │
│  │  Native APIs│    │  Cytoscape.js   │ │
│  └─────────────┘    └─────────────────┘ │
└─────────────────────────────────────────┘
```

### Zalety (Pozytywy)

| # | Zaleta | Opis | Waga |
|---|--------|------|------|
| 1 | **Dojrzałość** | 10+ lat rozwoju, stabilny, dobrze udokumentowany | ⭐⭐⭐⭐⭐ |
| 2 | **Ekosystem** | Ogromna społeczność, tysiące pluginów i narzędzi | ⭐⭐⭐⭐⭐ |
| 3 | **Kompatybilność** | 100% zgodność z React/TypeScript bez modyfikacji kodu | ⭐⭐⭐⭐⭐ |
| 4 | **Node.js integration** | Pełny dostęp do API Node.js (fs, path, child_process) | ⭐⭐⭐⭐⭐ |
| 5 | **DevTools** | Chrome DevTools wbudowane, łatwe debugowanie | ⭐⭐⭐⭐⭐ |
| 6 | **Cross-platform** | Ten sam kod dla Windows, macOS, Linux | ⭐⭐⭐⭐ |
| 7 | **Auto-updater** | Wbudowany mechanizm aktualizacji (electron-updater) | ⭐⭐⭐⭐ |
| 8 | **Native modules** | Możliwość użycia natywnych modułów C++ | ⭐⭐⭐⭐ |
| 9 | **Electron Forge** | Kompletny toolchain do budowania i dystrybucji | ⭐⭐⭐⭐ |
| 10 | **VS Code example** | VS Code udowadnia, że można zbudować wydajną aplikację | ⭐⭐⭐⭐ |

### Wady (Negatywy)

| # | Wada | Opis | Waga | Mitygacja |
|---|------|------|------|-----------|
| 1 | **Rozmiar** | ~150-200MB instalator (zawiera Chromium) | ⭐⭐⭐⭐⭐ | Delta updates, ASAR compression |
| 2 | **Zużycie RAM** | 100-300MB bazowe + aplikacja | ⭐⭐⭐⭐ | Optymalizacja, lazy loading |
| 3 | **Czas uruchomienia** | 2-5 sekund cold start | ⭐⭐⭐ | Splash screen, preload |
| 4 | **Bezpieczeństwo** | Node.js integration = potencjalne luki | ⭐⭐⭐ | Context isolation, sandbox |
| 5 | **Duplicate engine** | Użytkownik może mieć Chrome + Electron app | ⭐⭐⭐ | Akceptowalne dla enterprise |
| 6 | **Updates Chromium** | Konieczność aktualizacji ze względu na CVE | ⭐⭐⭐ | Regularne aktualizacje |
| 7 | **Build time** | Długi czas budowania pakietu | ⭐⭐ | CI/CD cache |

### Koszty

| Aspekt | Koszt |
|--------|-------|
| Licencja | MIT (bezpłatna) |
| Nauka | Niski (dla deweloperów web) |
| Implementacja | 2-3 tygodnie |
| Utrzymanie | Średni |

### Ocena dla projektu

**Wynik: 8.5/10**

- ✅ Pełna kompatybilność z React+TypeScript+FluentUI
- ✅ Łatwa integracja z DuckDB (via better-sqlite3 lub duckdb-node)
- ✅ Sprawdzone w podobnych aplikacjach (VS Code)
- ⚠️ Duży rozmiar aplikacji
- ⚠️ Wyższe zużycie pamięci

---

## Rozwiązanie 2: Tauri

### Opis

Tauri to nowoczesny framework do budowania lekkich aplikacji desktopowych. Używa systemowego WebView (Edge WebView2 na Windows) zamiast dołączania Chromium. Backend napisany w Rust.

### Architektura

```text
┌─────────────────────────────────────────┐
│            Tauri Application             │
├─────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────────┐ │
│  │   Rust      │    │   WebView2      │ │
│  │   Core      │◄──►│   (System)      │ │
│  │             │    │                 │ │
│  └─────────────┘    └─────────────────┘ │
│         │                    │          │
│         ▼                    ▼          │
│  ┌─────────────┐    ┌─────────────────┐ │
│  │  DuckDB     │    │  React+TS App   │ │
│  │  File System│    │  FluentUI       │ │
│  │  Native APIs│    │  Cytoscape.js   │ │
│  └─────────────┘    └─────────────────┘ │
└─────────────────────────────────────────┘
```

### Zalety (Pozytywy)

| # | Zaleta | Opis | Waga |
|---|--------|------|------|
| 1 | **Rozmiar** | 3-10MB instalator (bez silnika przeglądarki) | ⭐⭐⭐⭐⭐ |
| 2 | **Wydajność** | Rust backend = bardzo szybki, niskie zużycie RAM | ⭐⭐⭐⭐⭐ |
| 3 | **Bezpieczeństwo** | Domyślny sandbox, brak Node.js exposure | ⭐⭐⭐⭐⭐ |
| 4 | **Zużycie RAM** | 30-80MB bazowe (używa systemowego WebView) | ⭐⭐⭐⭐⭐ |
| 5 | **Czas uruchomienia** | <1 sekunda (natywny startup) | ⭐⭐⭐⭐⭐ |
| 6 | **Nowoczesność** | Aktywny rozwój, nowoczesne API | ⭐⭐⭐⭐ |
| 7 | **Cross-platform** | Windows, macOS, Linux + mobile (v2) | ⭐⭐⭐⭐ |
| 8 | **Auto-updater** | Wbudowany updater z podpisywaniem | ⭐⭐⭐⭐ |
| 9 | **Rust ecosystem** | Dostęp do wydajnych bibliotek Rust | ⭐⭐⭐⭐ |
| 10 | **System tray** | Natywne wsparcie dla system tray | ⭐⭐⭐⭐ |

### Wady (Negatywy)

| # | Wada | Opis | Waga | Mitygacja |
|---|------|------|------|-----------|
| 1 | **Rust learning curve** | Backend wymaga znajomości Rust | ⭐⭐⭐⭐⭐ | Gotowe template'y, minimalna customizacja |
| 2 | **Młodszy ekosystem** | Mniejsza społeczność niż Electron | ⭐⭐⭐⭐ | Szybko rośnie, dobra dokumentacja |
| 3 | **WebView differences** | Różnice między WebView na różnych OS | ⭐⭐⭐ | Testowanie cross-platform |
| 4 | **DuckDB integration** | Wymaga Rust bindings lub IPC | ⭐⭐⭐ | duckdb-rs crate dostępny |
| 5 | **Debug tooling** | Słabsze narzędzia debug niż Electron | ⭐⭐⭐ | Browser DevTools nadal dostępne |
| 6 | **Native modules** | Ograniczone wsparcie dla native Node modules | ⭐⭐⭐ | Rust alternatywy |
| 7 | **Breaking changes** | v2 wprowadza zmiany API | ⭐⭐ | Stabilizacja w toku |

### Koszty

| Aspekt | Koszt |
|--------|-------|
| Licencja | MIT/Apache 2.0 (bezpłatna) |
| Nauka | Średni-Wysoki (Rust) |
| Implementacja | 3-5 tygodni |
| Utrzymanie | Niski-Średni |

### Ocena dla projektu

**Wynik: 8.0/10**

- ✅ Znacznie mniejszy rozmiar i zużycie zasobów
- ✅ Lepsza wydajność dla operacji natywnych
- ✅ Nowoczesne bezpieczeństwo
- ⚠️ Wymaga nauki Rust dla zaawansowanych funkcji
- ⚠️ Integracja DuckDB może być bardziej złożona

---

## Rozwiązanie 3: NW.js (node-webkit)

### Opis

NW.js to alternatywa dla Electron, również łącząca Chromium z Node.js. Kluczowa różnica: pozwala na bezpośrednie wywołanie Node.js API z kontekstu DOM.

### Architektura

```text
┌─────────────────────────────────────────┐
│            NW.js Application             │
├─────────────────────────────────────────┤
│  ┌─────────────────────────────────────┐│
│  │      Unified Context                ││
│  │   (Chromium + Node.js merged)       ││
│  │                                     ││
│  │   ┌───────────┐  ┌───────────────┐ ││
│  │   │  React+TS │  │  Node.js APIs │ ││
│  │   │  FluentUI │  │  (fs, path)   │ ││
│  │   └───────────┘  └───────────────┘ ││
│  └─────────────────────────────────────┘│
│                    │                     │
│                    ▼                     │
│         ┌─────────────────┐             │
│         │     DuckDB      │             │
│         │   File System   │             │
│         └─────────────────┘             │
└─────────────────────────────────────────┘
```

### Zalety (Pozytywy)

| # | Zaleta | Opis | Waga |
|---|--------|------|------|
| 1 | **Unified context** | Node.js API dostępne bezpośrednio w DOM | ⭐⭐⭐⭐ |
| 2 | **Prostota migracji** | Łatwa konwersja z web app | ⭐⭐⭐⭐ |
| 3 | **Source protection** | Wbudowane szyfrowanie źródeł (nwjc) | ⭐⭐⭐⭐ |
| 4 | **Legacy support** | Wsparcie dla starszych wersji Windows | ⭐⭐⭐ |
| 5 | **Chrome Apps migration** | Łatwa migracja z Chrome Apps | ⭐⭐⭐ |

### Wady (Negatywy)

| # | Wada | Opis | Waga | Mitygacja |
|---|------|------|------|-----------|
| 1 | **Mniejsza społeczność** | Znacznie mniejsza niż Electron | ⭐⭐⭐⭐⭐ | - |
| 2 | **Security concerns** | Unified context = potencjalne luki XSS | ⭐⭐⭐⭐⭐ | Sanityzacja, CSP |
| 3 | **Rozwój spowolniony** | Mniej aktywny niż Electron/Tauri | ⭐⭐⭐⭐ | - |
| 4 | **Rozmiar** | Podobny do Electron (~150MB) | ⭐⭐⭐⭐ | - |
| 5 | **Tooling** | Słabsze narzędzia build/package | ⭐⭐⭐ | Ręczna konfiguracja |
| 6 | **Dokumentacja** | Mniej kompletna dokumentacja | ⭐⭐⭐ | Społeczność |

### Koszty

| Aspekt | Koszt |
|--------|-------|
| Licencja | MIT (bezpłatna) |
| Nauka | Niski |
| Implementacja | 2-3 tygodnie |
| Utrzymanie | Średni-Wysoki (mniej wsparcia) |

### Ocena dla projektu

**Wynik: 5.5/10**

- ✅ Prosta migracja z web
- ⚠️ Mniejsza społeczność i wolniejszy rozwój
- ❌ Gorsze bezpieczeństwo
- ❌ Mniej narzędzi i wsparcia

---

## Rozwiązanie 4: Progressive Web App (PWA)

### Opis

PWA to aplikacja webowa z rozszerzonymi możliwościami: instalacja na urządzeniu, praca offline, powiadomienia push. Nie wymaga oddzielnego framework'a.

### Architektura

```text
┌─────────────────────────────────────────┐
│              PWA Application             │
├─────────────────────────────────────────┤
│  ┌─────────────────────────────────────┐│
│  │         Browser (Edge/Chrome)        ││
│  │  ┌─────────────────────────────────┐││
│  │  │        Service Worker           │││
│  │  │   (Offline, Cache, Sync)        │││
│  │  └─────────────────────────────────┘││
│  │  ┌─────────────────────────────────┐││
│  │  │        React+TS App             │││
│  │  │        FluentUI                 │││
│  │  └─────────────────────────────────┘││
│  └─────────────────────────────────────┘│
│                    │                     │
│                    ▼                     │
│  ┌─────────────────────────────────────┐│
│  │   IndexedDB / LocalStorage          ││
│  │   (Limited storage)                  ││
│  └─────────────────────────────────────┘│
└─────────────────────────────────────────┘
```

### Zalety (Pozytywy)

| # | Zaleta | Opis | Waga |
|---|--------|------|------|
| 1 | **Zero instalacji** | Użytkownik może "zainstalować" z przeglądarki | ⭐⭐⭐⭐⭐ |
| 2 | **Auto-update** | Zawsze najnowsza wersja (web) | ⭐⭐⭐⭐⭐ |
| 3 | **Cross-platform** | Działa wszędzie gdzie jest przeglądarka | ⭐⭐⭐⭐⭐ |
| 4 | **Rozmiar** | Minimalny footprint (tylko cache) | ⭐⭐⭐⭐⭐ |
| 5 | **Brak dodatkowego kodu** | Ten sam codebase web + desktop | ⭐⭐⭐⭐ |
| 6 | **SEO friendly** | Może być indeksowana | ⭐⭐⭐ |

### Wady (Negatywy)

| # | Wada | Opis | Waga | Mitygacja |
|---|------|------|------|-----------|
| 1 | **Brak dostępu do FS** | Ograniczony dostęp do systemu plików | ⭐⭐⭐⭐⭐ | File System Access API (limited) |
| 2 | **Brak Node.js** | Nie można uruchomić DuckDB lokalnie | ⭐⭐⭐⭐⭐ | WebAssembly DuckDB (ograniczony) |
| 3 | **Storage limits** | IndexedDB ma limity (~50MB default) | ⭐⭐⭐⭐⭐ | Wymaga zgody użytkownika |
| 4 | **Offline ograniczony** | Cache ma limity, brak pełnego offline | ⭐⭐⭐⭐ | Service Worker strategies |
| 5 | **Native look** | Wygląda jak strona web, nie jak app | ⭐⭐⭐ | FluentUI pomaga |
| 6 | **Browser dependency** | Wymaga przeglądarki w tle | ⭐⭐⭐ | - |
| 7 | **System integration** | Brak dostępu do system tray, menu | ⭐⭐⭐⭐ | - |

### Koszty

| Aspekt | Koszt |
|--------|-------|
| Licencja | N/A |
| Nauka | Bardzo niski |
| Implementacja | 1 tydzień |
| Utrzymanie | Bardzo niski |

### Ocena dla projektu

**Wynik: 4.0/10**

- ✅ Najprostsza implementacja
- ❌ **BLOKER**: Brak możliwości uruchomienia DuckDB lokalnie z pełną funkcjonalnością
- ❌ **BLOKER**: Ograniczony dostęp do systemu plików
- ❌ Nie spełnia wymagania "klasycznej aplikacji Windows"

---

## Rozwiązanie 5: WebView2 (Microsoft Edge)

### Opis

WebView2 to kontrolka Microsoft pozwalająca osadzić silnik Edge (Chromium) w aplikacji natywnej. Wymaga napisania host application w C#/C++/WinUI.

### Architektura

```text
┌─────────────────────────────────────────┐
│         Native Windows Application       │
│              (C#/WinUI)                  │
├─────────────────────────────────────────┤
│  ┌─────────────────────────────────────┐│
│  │    WebView2 Control (Edge Engine)   ││
│  │  ┌─────────────────────────────────┐││
│  │  │        React+TS App             │││
│  │  │        FluentUI                 │││
│  │  └─────────────────────────────────┘││
│  └─────────────────────────────────────┘│
│         │              │                 │
│         ▼              ▼                 │
│  ┌───────────┐  ┌─────────────────┐     │
│  │  .NET     │  │   PostMessage   │     │
│  │  Backend  │  │   Bridge        │     │
│  │  (DuckDB) │  │                 │     │
│  └───────────┘  └─────────────────┘     │
└─────────────────────────────────────────┘
```

### Zalety (Pozytywy)

| # | Zaleta | Opis | Waga |
|---|--------|------|------|
| 1 | **Rozmiar** | Mały instalator (~5-20MB), Edge na systemie | ⭐⭐⭐⭐⭐ |
| 2 | **Native Windows** | Pełna integracja z Windows (WinUI 3) | ⭐⭐⭐⭐⭐ |
| 3 | **Microsoft support** | Oficjalne wsparcie Microsoft | ⭐⭐⭐⭐⭐ |
| 4 | **System WebView** | Używa zainstalowanego Edge | ⭐⭐⭐⭐⭐ |
| 5 | **.NET integration** | Pełny dostęp do .NET ecosystem | ⭐⭐⭐⭐ |
| 6 | **Performance** | Wydajność natywnej aplikacji | ⭐⭐⭐⭐ |
| 7 | **Enterprise ready** | Polityki GPO, SCCM deployment | ⭐⭐⭐⭐ |

### Wady (Negatywy)

| # | Wada | Opis | Waga | Mitygacja |
|---|------|------|------|-----------|
| 1 | **Windows only** | Brak cross-platform | ⭐⭐⭐⭐⭐ | Akceptowalne jeśli tylko Windows |
| 2 | **C#/.NET requirement** | Wymaga pisania host app w C# | ⭐⭐⭐⭐ | Dodatkowy skill |
| 3 | **Dual stack** | TypeScript + C# = dwa języki | ⭐⭐⭐⭐ | IPC bridge |
| 4 | **Edge dependency** | Wymaga Edge WebView2 Runtime | ⭐⭐⭐ | Auto-install w instalatorze |
| 5 | **Complex IPC** | Komunikacja JS↔C# przez postMessage | ⭐⭐⭐ | Wrapper library |
| 6 | **Learning curve** | WinUI 3 / .NET Desktop | ⭐⭐⭐ | Dokumentacja MS |

### Koszty

| Aspekt | Koszt |
|--------|-------|
| Licencja | Bezpłatna |
| Nauka | Średni-Wysoki (C#, WinUI) |
| Implementacja | 4-6 tygodni |
| Utrzymanie | Średni |

### Ocena dla projektu

**Wynik: 7.0/10**

- ✅ Najlepsza integracja z Windows
- ✅ Mały rozmiar dzięki systemowemu Edge
- ✅ Wsparcie Microsoft
- ⚠️ Wymaga C#/.NET dla host app
- ❌ Brak cross-platform (tylko Windows)

---

## Porównanie rozwiązań

### Tabela porównawcza

| Kryterium | Electron | Tauri | NW.js | PWA | WebView2 |
|-----------|----------|-------|-------|-----|----------|
| **Rozmiar instalatora** | ~150MB | ~5-10MB | ~150MB | ~0MB | ~10-20MB |
| **Zużycie RAM (base)** | 150-300MB | 30-80MB | 150-300MB | Browser | 50-100MB |
| **Czas startu** | 2-5s | <1s | 2-5s | Instant | 1-2s |
| **Cross-platform** | ✅ | ✅ | ✅ | ✅ | ❌ Windows |
| **Node.js API** | ✅ | ❌ (Rust) | ✅ | ❌ | ❌ (.NET) |
| **File System access** | ✅ Full | ✅ Full | ✅ Full | ⚠️ Limited | ✅ Full |
| **DuckDB integration** | ✅ Easy | ⚠️ Rust | ✅ Easy | ❌ Limited | ✅ .NET |
| **Security** | ⚠️ Medium | ✅ High | ❌ Low | ✅ High | ✅ High |
| **Dojrzałość** | ✅ High | ⚠️ Medium | ⚠️ Medium | ✅ High | ✅ High |
| **Społeczność** | ✅ Large | ⚠️ Growing | ❌ Small | ✅ Large | ⚠️ Medium |
| **Auto-update** | ✅ Built-in | ✅ Built-in | ⚠️ Manual | ✅ Auto | ✅ MSIX |
| **Native look** | ⚠️ Medium | ⚠️ Medium | ⚠️ Medium | ❌ Web | ✅ Native |

### Punktacja ważona

| Kryterium | Waga | Electron | Tauri | NW.js | PWA | WebView2 |
|-----------|------|----------|-------|-------|-----|----------|
| Kompatybilność z React+TS | 20% | 10 | 9 | 10 | 10 | 8 |
| DuckDB integration | 20% | 10 | 7 | 10 | 2 | 8 |
| Rozmiar i wydajność | 15% | 5 | 10 | 5 | 10 | 9 |
| Dojrzałość/stabilność | 15% | 10 | 7 | 6 | 9 | 9 |
| Bezpieczeństwo | 10% | 7 | 10 | 4 | 9 | 9 |
| Cross-platform | 10% | 10 | 10 | 10 | 10 | 0 |
| Łatwość implementacji | 10% | 9 | 6 | 8 | 10 | 5 |
| **SUMA WAŻONA** | 100% | **8.65** | **8.10** | **7.50** | **7.70** | **6.90** |

### Ranking końcowy

1. **🥇 Electron - 8.65/10**
2. **🥈 Tauri - 8.10/10**
3. **🥉 PWA - 7.70/10** (ale BLOKER: brak DuckDB)
4. **NW.js - 7.50/10**
5. **WebView2 - 6.90/10** (brak cross-platform)

---

## Decyzja

### Rekomendacja: Electron

Po szczegółowej analizie wszystkich rozwiązań, **rekomendujemy Electron** jako technologię do uruchamiania aplikacji React+TypeScript jako klasycznej aplikacji Windows.

### Uzasadnienie

1. **Najlepsza kompatybilność**: 100% zgodność z istniejącym kodem React+TypeScript+FluentUI bez modyfikacji

2. **Łatwa integracja DuckDB**: Możliwość użycia `duckdb` package bezpośrednio w Node.js (main process)

3. **Sprawdzone rozwiązanie**: VS Code udowadnia, że można zbudować wydajną aplikację analityczną w Electron

4. **Dojrzały ekosystem**: Tysiące przykładów, pluginów, narzędzi

5. **Cross-platform**: Możliwość łatwego rozszerzenia na macOS/Linux w przyszłości

6. **Znany stack**: Zespół nie musi uczyć się nowych języków (Rust, C#)

### Alternatywa: Tauri

Jeśli rozmiar aplikacji i zużycie zasobów są krytyczne, **Tauri jest rekomendowaną alternatywą** pod warunkiem:

- Zespół ma możliwość nauki Rust
- Akceptowalna jest złożoność integracji DuckDB przez Rust
- Projekt może poczekać na stabilizację Tauri v2

### Wykluczenia

- **PWA**: Wykluczone ze względu na brak możliwości pełnej integracji DuckDB i ograniczony dostęp do systemu plików
- **NW.js**: Wykluczone ze względu na mniejszą społeczność, gorsze bezpieczeństwo i wolniejszy rozwój
- **WebView2**: Wykluczone ze względu na brak cross-platform i konieczność dual-stack (TypeScript + C#)

---

## Plan implementacji (Electron)

### Faza 1: Setup (Tydzień 1)

1. Inicjalizacja projektu Electron z Vite
2. Konfiguracja TypeScript dla main/renderer process
3. Integracja istniejącego kodu React+FluentUI
4. Setup electron-builder

### Faza 2: DuckDB Integration (Tydzień 2)

1. Konfiguracja DuckDB w main process
2. IPC bridge dla komunikacji renderer↔main
3. Testy wydajnościowe

### Faza 3: Native Features (Tydzień 3)

1. System tray integration
2. File associations
3. Auto-updater setup
4. Instalator (NSIS/MSI)

### Faza 4: Testing & Polish (Tydzień 4)

1. E2E tests z Playwright
2. Security audit
3. Performance optimization
4. Documentation

### Szacowany czas: 4 tygodnie

---

## Konsekwencje decyzji

### Korzyści

1. Szybka implementacja dzięki znajomości technologii
2. Pełna funkcjonalność DuckDB bez kompromisów
3. Możliwość rozszerzenia na inne platformy
4. Dostęp do bogatego ekosystemu Electron
5. Łatwe debugowanie z Chrome DevTools

### Ryzyka i mitygacje

| Ryzyko | Mitygacja |
|--------|-----------|
| Duży rozmiar instalatora (~150MB) | Delta updates, ASAR compression |
| Wyższe zużycie RAM | Lazy loading, optymalizacja |
| Bezpieczeństwo (Node.js exposure) | Context isolation, sandbox mode |
| Długi czas budowania | CI/CD cache, incremental builds |

---

## Przyszłe prace

1. **Proof of Concept**: Stworzenie minimalnej aplikacji Electron z React+DuckDB
2. **Benchmark**: Porównanie wydajności Electron vs obecna wersja web
3. **Security audit**: Przegląd bezpieczeństwa przed wdrożeniem produkcyjnym
4. **Tauri evaluation**: Ponowna ocena Tauri po stabilizacji v2 (Q2 2026)

---

## Źródła i referencje

### Electron

- [Electron Official Website](https://www.electronjs.org/)
- [Electron Documentation](https://www.electronjs.org/docs)
- [Electron Forge](https://www.electronforge.io/)
- [electron-builder](https://www.electron.build/)

### Tauri

- [Tauri Official Website](https://tauri.app/)
- [Tauri Documentation](https://tauri.app/v1/guides/)
- [Tauri v2 Roadmap](https://tauri.app/blog/roadmap-to-tauri-2-0/)

### NW.js

- [NW.js Official Website](https://nwjs.io/)
- [NW.js Documentation](https://docs.nwjs.io/)

### WebView2

- [Microsoft WebView2](https://developer.microsoft.com/en-us/microsoft-edge/webview2/)
- [WebView2 Documentation](https://docs.microsoft.com/en-us/microsoft-edge/webview2/)

### DuckDB

- [DuckDB Node.js](https://duckdb.org/docs/api/nodejs/overview)
- [DuckDB Rust](https://docs.rs/duckdb/latest/duckdb/)

### Porównania

- [Electron vs Tauri](https://www.levminer.com/blog/tauri-vs-electron)
- [Desktop App Frameworks 2024](https://blog.nicco.io/2024/01/10/electron-alternatives/)
