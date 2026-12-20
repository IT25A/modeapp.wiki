
# Frontend-Aufbau und Code-Style

## 1. Überblick

Das Frontend wurde mit React und TypeScript umgesetzt. Die Anwendung ist in einzelne Seiten und wiederverwendbare Komponenten aufgeteilt.

Ziel ist eine übersichtliche Struktur, bei der Darstellung, Datenverarbeitung und Kommunikation mit dem Backend möglichst klar voneinander getrennt sind.

## 2. Projektstruktur

Die relevanten Dateien befinden sich unter `frontend/src`.

| Ordner / Datei | Verantwortlichkeit |
|---|---|
| `api/` | HTTP-Kommunikation mit dem Backend |
| `components/` | Wiederverwendbare UI-Komponenten |
| `pages/` | Einzelne Anwendungsseiten |
| `types/` | Gemeinsame TypeScript-Typen |
| `constants/` | Zentrale Auswahlmöglichkeiten und Regeln |
| `styles/base/` | Grundlegende Gestaltung und Typografie |
| `styles/components/` | Gestaltung einzelner Komponenten |
| `styles/layout/` | Seitenaufbau und Navigation |
| `styles/themes/` | Helles und dunkles Theme |
| `App.tsx` | Zentrale Navigation und Anmeldestatus |
| `main.tsx` | Einstiegspunkt der Anwendung |

## 3. Seiten und Komponenten

### Pages

Die Seiten bilden die einzelnen Funktionsbereiche der Anwendung ab.

Beispiele:

- `MyItemsPage.tsx`: Verwaltung des eigenen Kleiderschranks
- `FriendsPage.tsx`: Freundesverwaltung
- `LendingPage.tsx`: Ausleihverwaltung
- `CreateCombination.tsx`: Erstellung eigener Outfits
- `SavedCombinations.tsx`: Verwaltung gespeicherter Outfits
- `OutfitSuggestions.tsx`: Automatische Outfit-Vorschläge

### Components

Komponenten übernehmen kleinere, wiederverwendbare Aufgaben.

Beispiele:

- `Header.tsx`: Navigation
- `ItemCard.tsx`: Darstellung eines Kleidungsstücks
- `ItemForm.tsx`: Eingabe und Bearbeitung von Items
- `ItemFilter.tsx`: Filtermöglichkeiten
- `ItemSort.tsx`: Sortierung
- `OutfitCheck.tsx`: Prüfung der Farbharmonie

Durch diese Aufteilung müssen wiederkehrende Elemente nicht mehrfach implementiert werden.

## 4. API-Kommunikation

Die Kommunikation mit dem Backend ist in eigenen Modulen unter `api/` organisiert.

| Datei | Aufgabe |
|---|---|
| `auth.ts` | Anmeldung und Authentifizierungsdaten |
| `users.ts` | Benutzersuche |
| `items.ts` | Kleidungsstücke und Bilder |
| `friends.ts` | Freundschaften |
| `loans.ts` | Ausleihanfragen |

Die Seiten verwenden die bereitgestellten Funktionen, anstatt die HTTP-Anfragen selbst überall neu zu implementieren.

Dadurch bleiben die Komponenten übersichtlicher und die Kommunikation ist zentral organisiert.

## 5. React und TypeScript

### React-Hooks

Für die Verwaltung des Zustands werden hauptsächlich folgende Hooks verwendet:

| Hook | Verwendung |
|---|---|
| `useState()` | Verwaltung von Formularen, Daten und UI-Zuständen |
| `useEffect()` | Ausführen von Aktionen beim Laden oder bei Änderungen |
| `useRef()` | Referenzen auf DOM-Elemente und andere Werte |

Die Hooks ermöglichen eine zustandsbasierte Darstellung. Änderungen an den Daten führen automatisch zu einer Aktualisierung der Benutzeroberfläche.

### TypeScript

Gemeinsame Datenstrukturen werden über TypeScript-Typen und Interfaces definiert.

Beispielsweise befindet sich der Item-Typ unter `types/Item.ts`.

Dadurch können Datenstrukturen bereits während der Entwicklung überprüft werden. Das reduziert Fehler bei der Verarbeitung von API-Antworten.

## 6. Navigation

Die Navigation wird zentral in `App.tsx` verwaltet.

Die einzelnen Seiten werden anhand des URL-Hashes ausgewählt.

Beispiele:

| URL-Hash | Seite |
|---|---|
| `#/` | Startseite |
| `#/mein-kleiderschrank` | Eigener Kleiderschrank |
| `#/freunde` | Freundesverwaltung |
| `#/ausleihen` | Ausleihverwaltung |
| `#/eigene-kombination` | Kombination erstellen |
| `#/meine-kombinationen` | Gespeicherte Kombinationen |
| `#/outfit-vorschlaege` | Outfit-Vorschläge |
| `#/spiegel` | Digitaler Spiegel |

Ohne Anmeldung wird zunächst die Authentifizierungsseite angezeigt.

## 7. Styling mit SCSS

Die Gestaltung ist in mehrere Bereiche unterteilt.

**Base:**  
Grundlegende Einstellungen, Reset-Regeln und Typografie.

**Components:**  
Individuelle Styles für Formulare, Buttons, Karten, Filter und weitere Komponenten.

**Layout:**  
Gestaltung der Navigation und des allgemeinen Seitenaufbaus.

**Themes:**  
Definition des hellen und dunklen Designs.

Wiederkehrende Farben werden über CSS-Variablen definiert. Dadurch können beide Themes zentral angepasst werden.

## 8. Code-Style und Konventionen

Für eine einheitliche Codebasis gelten folgende Grundsätze:

| Bereich | Konvention |
|---|---|
| React-Komponenten | PascalCase |
| TypeScript-Funktionen | camelCase |
| Variablen | camelCase |
| Konstanten | Aussagekräftige Namen |
| SCSS-Klassen | kebab-case |
| Dateinamen von Komponenten | PascalCase |

Zusätzlich wird auf eine einheitliche Einrückung und übersichtliche Formatierung geachtet.

Kommentare sollen den Zweck oder die Funktionsweise erklären und nicht nur den Code wiederholen.

Öffentliche Methoden und wichtige Funktionen sollen nachvollziehbar dokumentiert sein.

## 9. Qualitätssicherung

Für die Überprüfung des Frontends stehen folgende Befehle zur Verfügung:

```bash
npm run build
```

Erstellt die Produktionsversion und überprüft dabei die TypeScript-Typen.

```bash
npm run lint
```

Überprüft den Code mithilfe von Oxlint auf mögliche Probleme.

## 10. Architekturentscheidungen

**Wiederverwendbare Komponenten:**  
Gemeinsame UI-Elemente werden zentral implementiert und in mehreren Seiten verwendet.

**Zentrale API-Module:**  
Die Kommunikation mit dem Backend wird von den Seiten getrennt. Das erleichtert spätere Änderungen an den Schnittstellen.

**TypeScript statt unkontrollierter Datenstrukturen:**  
Typdefinitionen sorgen für eine bessere Nachvollziehbarkeit der Daten und unterstützen die Fehlererkennung während der Entwicklung.

**SCSS-Aufteilung:**  
Styles werden nach ihrer Zuständigkeit organisiert. Dadurch bleiben die einzelnen Stylesheets übersichtlich.

**Einfache Navigation:**  
Für den Umfang der Anwendung wird eine Hash-basierte Navigation verwendet. Eine zusätzliche Routing-Bibliothek ist dadurch nicht notwendig.
