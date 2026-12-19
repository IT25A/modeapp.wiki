# Gespeicherte Kombinationen

## 1. Überblick

Diese Funktion ermöglicht es Benutzern, ihre gespeicherten Outfit-Kombinationen anzuzeigen, zu filtern, zu bearbeiten und zu löschen.

## 2. Beteiligte Dateien

| Datei | Verantwortlichkeit |
|---|---|
| `SavedCombinations.tsx` | Anzeige und Verwaltung gespeicherter Kombinationen |
| `OutfitCheck.tsx` | Bewertung der Farbharmonie |
| `CombinationController.java` | Bereitstellung der REST-Schnittstellen |
| `CombinationService.java` | Geschäftslogik und Validierung |
| `CombinationRepository.java` | Datenbankzugriffe, Filterung und Pagination |
| `CombinationResponse.java` | Rückgabe der Kombinationsdaten |

## 3. Frontend – SavedCombinations.tsx

Die Komponente verwendet `useState()` zur Verwaltung der gespeicherten Kombinationen, Filter, Seiteninformationen und des Bearbeitungszustands.

### Wichtige Funktionen

| Funktion | Beschreibung |
|---|---|
| `loadCombinations()` | Lädt gespeicherte Kombinationen und zugehörige Kleidungsstücke. |
| `editCombination()` | Lädt eine einzelne Kombination zur Bearbeitung. |
| `updateCombination()` | Überprüft und speichert die vorgenommenen Änderungen. |
| `deleteCombination()` | Löscht eine Kombination nach Bestätigung durch den Benutzer. |

Beim Bearbeiten einer Kombination kann der Benutzer den Namen und die ausgewählten Kleidungsstücke ändern.

## 4. Filterung und Pagination

Gespeicherte Kombinationen können nach folgenden Kriterien gefiltert werden:

- Name
- Jahreszeit
- Anlass

Die Pagination erfolgt serverseitig mithilfe von `PageRequest` und `PagedModel`.

Das Frontend fordert pro Seite vier Kombinationen an. Neben den Kombinationen liefert das Backend zusätzliche Seiteninformationen wie die Gesamtanzahl der Seiten und Elemente zurück.

Nach einer Bearbeitung oder Löschung wird die aktuelle Seite erneut geladen.

## 5. Kommunikation mit dem Backend

| HTTP-Methode | Endpunkt | Beschreibung |
|---|---|---|
| GET | `/api/combinations/mine?page=0&size=4` | Kombinationen paginiert abrufen |
| GET | `/api/items/mine` | Zugehörige Kleidungsstücke abrufen |
| GET | `/api/combinations/{id}` | Einzelne Kombination abrufen |
| PUT | `/api/combinations/{id}` | Kombination bearbeiten |
| DELETE | `/api/combinations/{id}` | Kombination löschen |

Das Backend überprüft bei jeder entsprechenden Anfrage, ob die Kombination dem angemeldeten Benutzer gehört.

## 6. Outfit Check

Die Komponente `OutfitCheck.tsx` wird innerhalb von `SavedCombinations.tsx` eingebunden.

Sie überprüft die Farbharmonie der einzelnen Kombinationen und gibt Hinweise auf harmonische oder kontrastreiche Farbkombinationen.

## 7. Architekturentscheidung

Durch die serverseitige Pagination müssen nicht alle gespeicherten Kombinationen gleichzeitig übertragen werden. Dies reduziert die übertragene Datenmenge bei einer größeren Anzahl gespeicherter Outfits.