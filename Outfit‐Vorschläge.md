# Automatische Outfit-Vorschläge

## 1. Überblick

Diese Funktion generiert automatisch passende Outfit-Kombinationen aus dem eigenen Kleiderschrank. Dabei werden Jahreszeit, Anlass, Farben und Kleidungskategorien berücksichtigt.

## 2. Beteiligte Dateien

| Datei | Verantwortlichkeit |
|---|---|
| `OutfitSuggestions.tsx` | Benutzeroberfläche, Filterung, Anzeige und Speicherung der Vorschläge |
| `CombinationController.java` | Bereitstellung der REST-Schnittstellen |
| `CombinationService.java` | Algorithmus zur Generierung der Outfit-Vorschläge |
| `ItemRepository.java` | Abrufen der Kleidungsstücke |
| `CombinationRepository.java` | Speicherung ausgewählter Kombinationen |

## 3. Frontend – OutfitSuggestions.tsx

Die Komponente verwendet `useState()` zur Verwaltung der ausgewählten Filter, Kleidungsstücke, Vorschläge und Ladezustände.

### Wichtige Funktionen

| Funktion | Beschreibung |
|---|---|
| `loadSuggestions()` | Ruft Kleidungsstücke und passende Outfit-Vorschläge vom Backend ab. |
| `outfitKey()` | Erstellt aus sortierten Item-IDs einen eindeutigen Vergleichsschlüssel für ein Outfit. |
| `saveOutfit()` | Überprüft, ob das Outfit bereits gespeichert wurde, und speichert es nach Eingabe eines Namens. |

## 4. Backend – Generierung der Vorschläge

Die Methode `suggestCombinations()` im `CombinationService` übernimmt die Erstellung der Outfit-Vorschläge.

Dabei werden folgende Schritte ausgeführt:

1. Eigene Kleidungsstücke aus der Datenbank laden.
2. Ausgeliehene Kleidungsstücke ausschließen.
3. Nach Jahreszeit und Anlass filtern.
4. Kleidungsstücke nach Kategorien gruppieren.
5. Farblich passende Kombinationen erstellen.
6. Passende Schuhe, Schmuck und Accessoires ergänzen, sofern vorhanden.

### Hilfsmethoden

| Methode | Beschreibung |
|---|---|
| `filterByCategory()` | Gruppiert Kleidungsstücke nach Kategorien. |
| `colorsMatch()` | Überprüft die Übereinstimmung der Farben. |
| `normalizeColor()` | Vereinheitlicht deutsche und englische Farbbezeichnungen. |
| `addOutfitSuggestions()` | Ergänzt das Grundoutfit um passende Schuhe. |
| `addFinalOutfit()` | Ergänzt Schmuck und Accessoires und erstellt die endgültige ID-Liste. |

## 5. Kommunikation mit dem Backend

| HTTP-Methode | Endpunkt | Beschreibung |
|---|---|---|
| GET | `/api/items/mine` | Eigene Kleidungsstücke abrufen |
| GET | `/api/combinations/suggestions` | Outfit-Vorschläge generieren |
| GET | `/api/combinations/mine` | Bereits gespeicherte Kombinationen prüfen |
| POST | `/api/combinations` | Ausgewählten Vorschlag speichern |

## 6. Datenfluss

```text
OutfitSuggestions.tsx
        |
        | GET /api/combinations/suggestions
        v
CombinationController
        |
        v
CombinationService
        |
        | Kleidungsstücke laden
        | Filtern und Farben überprüfen
        | Outfits generieren
        v
Liste von Item-IDs
        |
        v
Frontend: Outfit-Vorschläge anzeigen
```

## 7. Architekturentscheidung

Die Generierung der Vorschläge erfolgt regelbasiert im Backend. Dadurch bleibt die Geschäftslogik von der Benutzeroberfläche getrennt und kann unabhängig erweitert und getestet werden.