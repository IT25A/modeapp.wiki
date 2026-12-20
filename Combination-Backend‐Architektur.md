<html>
<body>
<!--StartFragment--><h1><span>Backend-Architektur – Kombinationsverwaltung</span></h1><p><span>Die Kombinationsverwaltung verwendet eine mehrschichtige Architektur, um die Verantwortlichkeiten innerhalb des Backends voneinander zu trennen.</span></p>

Klasse | Verantwortlichkeit
-- | --
CombinationController | Bereitstellung der REST-Endpunkte
CombinationService | Geschäftslogik, Validierung und Outfit-Generierung
CombinationRepository | Datenbankzugriffe, Filterung und Pagination
Combination | Datenmodell einer Kombination
CombinationRequest | Entgegennahme von Anfragedaten
CombinationResponse | Rückgabe von Daten an das Frontend

<h2><span>Datenfluss</span></h2><p><span>Frontend → Controller → Service → Repository → PostgreSQL</span></p><p><span>Die Kommunikation zwischen Frontend und Backend erfolgt über HTTP-Anfragen und JSON.</span></p><h2><span>Architekturentscheidung</span></h2><p><span>Durch die Trennung der Verantwortlichkeiten bleibt der Code übersichtlich, wartbar und unabhängig testbar. Die Verwendung von DTOs ermöglicht eine gezielte Übertragung der benötigten Daten zwischen Frontend und Backend.</span></p><p><span>Die Kombinationen werden dauerhaft in PostgreSQL gespeichert.

## Umsetzung der Kombinationsverwaltung (CRUD)

Die Kombinationsverwaltung unterstützt das Anlegen, Abrufen, Bearbeiten und Löschen von Outfit-Kombinationen.

### CombinationController.java

Der Controller stellt die REST-Endpunkte bereit, ermittelt den angemeldeten Benutzer und leitet die Anfragen an den `CombinationService` weiter.

| HTTP-Methode | Endpunkt | Beschreibung |
|---|---|---|
| POST | `/api/combinations` | Kombination erstellen |
| GET | `/api/combinations/mine` | Eigene Kombinationen abrufen |
| GET | `/api/combinations/{id}` | Einzelne Kombination abrufen |
| PUT | `/api/combinations/{id}` | Kombination bearbeiten |
| DELETE | `/api/combinations/{id}` | Kombination löschen |

### CombinationService.java

Der Service übernimmt die Geschäftslogik und Validierung der Kombinationen.

| Methode | Beschreibung |
|---|---|
| `createCombination()` | Erstellt und speichert eine neue Kombination. |
| `getCombinationsByUser()` | Ruft alle Kombinationen des Benutzers ab. |
| `getCombinationById()` | Ruft eine einzelne Kombination ab. |
| `updateCombination()` | Aktualisiert eine vorhandene Kombination. |
| `deleteCombination()` | Löscht eine vorhandene Kombination. |
| `getPaginatedCombinations()` | Ermöglicht Filterung und serverseitige Pagination. |
| `suggestCombinations()` | Generiert automatische Outfit-Vorschläge. |
| `mapToResponse()` | Wandelt eine Entity in ein Response-DTO um. |

### Kombination erstellen und bearbeiten

Beim Erstellen oder Bearbeiten einer Kombination überprüft der Service:

- Existenz der ausgewählten Kleidungsstücke
- Zugehörigkeit der Kleidungsstücke zum angemeldeten Benutzer
- Vorhandensein einer identischen Kombination

Die Duplikatprüfung erfolgt durch den Vergleich der Item-IDs als Mengen (`Set<Long>`). Dadurch spielt die Reihenfolge der ausgewählten Kleidungsstücke keine Rolle.

Nach erfolgreicher Überprüfung wird die Kombination über `combinationRepository.save()` gespeichert.

Beim Bearbeiten wird die vorhandene Kombination aktualisiert, anstatt eine neue Kombination anzulegen.

### CombinationRepository.java

Das Repository erweitert `JpaRepository<Combination, Long>` und ermöglicht dadurch den Zugriff auf die Datenbank.

Zusätzlich wurden eigene Abfragemethoden für benutzerspezifische Kombinationen, Filterung und Pagination implementiert.

### Combination.java

Die Entity bildet das Datenmodell einer Outfit-Kombination ab.

| Attribut | Beschreibung |
|---|---|
| `id` | Eindeutige ID |
| `name` | Name der Kombination |
| `description` | Optionale Beschreibung |
| `season` | Jahreszeit |
| `occasion` | Anlass |
| `owner` | Eigentümer der Kombination |
| `items` | Zugehörige Kleidungsstücke |

Die Beziehung zwischen Kombinationen und Kleidungsstücken wird über `@ManyToMany` und die Zwischentabelle `combination_items` realisiert.

Dadurch kann ein Kleidungsstück in mehreren Kombinationen verwendet werden.

### Request- und Response-DTOs

`CombinationRequest` definiert die Daten, die das Frontend beim Erstellen oder Bearbeiten übermittelt.

`CombinationResponse` definiert die Daten, die das Backend anschließend an das Frontend zurückgibt.

</span></p><!--EndFragment-->
</body>
</html>