# Eigene Kombination erstellen

## 1. Überblick

Diese Funktion ermöglicht es angemeldeten Benutzern, eigene Outfits aus ihrem digitalen Kleiderschrank zusammenzustellen und dauerhaft zu speichern.

## 2. Beteiligte Dateien

| Datei | Verantwortlichkeit |
|---|---|
| `CreateCombination.tsx` | Benutzeroberfläche, Auswahl und Erstellung von Outfits |
| `CombinationController.java` | Bereitstellung der REST-Schnittstellen |
| `CombinationService.java` | Geschäftslogik und Validierung |
| `CombinationRepository.java` | Datenbankzugriff |
| `Combination.java` | Datenmodell einer Kombination |
| `CombinationRequest.java` | Entgegennahme der Anfragedaten |
| `CombinationResponse.java` | Rückgabe der Daten an das Frontend |

## 3. Frontend – CreateCombination.tsx

Die Komponente verwendet `useState()` zur Verwaltung der Formulareingaben, Filter und ausgewählten Kleidungsstücke.

### Wichtige Funktionen

| Funktion | Beschreibung |
|---|---|
| `loadItems()` | Lädt die eigenen Kleidungsstücke und schließt ausgeliehene Items aus. |
| `toggleItem()` | Fügt ein Kleidungsstück zur Auswahl hinzu oder entfernt es. |
| `saveCombination()` | Überprüft die Eingaben und sendet die Kombination an das Backend. |
| `useEffect()` | Ruft beim Öffnen der Seite `loadItems()` auf. |

Die ausgewählten Kleidungsstücke werden anhand ihrer IDs im State `selectedItemIds` verwaltet.

Zusätzlich können die Kleidungsstücke nach Kategorie und Unterkategorie gefiltert werden.

### Validierung

- Der Name der Kombination ist ein Pflichtfeld.
- Mindestens ein Kleidungsstück muss ausgewählt werden.
- Bei unvollständigen oder ungewöhnlichen Kombinationen werden Hinweise angezeigt.
- Der Benutzer kann diese Hinweise bestätigen und das Outfit trotzdem speichern.

## 4. Kommunikation mit dem Backend

| HTTP-Methode | Endpunkt | Beschreibung |
|---|---|---|
| GET | `/api/items/mine` | Eigene Kleidungsstücke abrufen |
| POST | `/api/combinations` | Neue Kombination speichern |

Die Kommunikation erfolgt über `fetch()` und JSON. 
Für geschützte Anfragen wird `getAuthHeaders()` eingebunden.

Beim Speichern überprüft der `CombinationService`, ob die ausgewählten Kleidungsstücke existieren, dem angemeldeten Benutzer gehören und die Kombination bereits gespeichert wurde.

## 5. Datenfluss

```text
CreateCombination.tsx
        |
        | POST /api/combinations
        v
CombinationController
        |
        v
CombinationService
        |
        v
CombinationRepository
        |
        v
PostgreSQL
        |
        v
CombinationResponse
        |
        v
Frontend
```

## 6. Architekturentscheidung

Kombinationen referenzieren vorhandene Kleidungsstücke über ihre IDs. 
Durch eine Many-to-Many-Beziehung kann ein Kleidungsstück in mehreren Outfits verwendet werden, ohne es erneut in der Datenbank speichern zu müssen.

Weitere Informationen zum Backend befinden sich auf der Wiki-Seite
[Backend-Architektur – Kombinationsverwaltung](https://github.com/IT25A/modeapp/wiki/Backend%E2%80%90Architektur-%E2%80%93-Kombinationsverwaltung).