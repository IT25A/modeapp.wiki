
# Feature: Kleiderschrank

## 1. Überblick

Der digitale Kleiderschrank ermöglicht es Benutzern, ihre Kleidungsstücke zentral zu verwalten.

Items können erstellt, bearbeitet und gelöscht werden. Zusätzlich können Bilder hinterlegt und die Kleidungsstücke nach verschiedenen Eigenschaften gefiltert und sortiert werden.

Jedes Kleidungsstück gehört einem bestimmten Benutzer.

## 2. Beteiligte Dateien

| Datei | Verantwortlichkeit |
|---|---|
| `MyItemsPage.tsx` | Verwaltung und Anzeige der eigenen Kleidungsstücke |
| `ItemCard.tsx` | Darstellung eines einzelnen Kleidungsstücks |
| `ItemForm.tsx` | Formular zum Erstellen und Bearbeiten |
| `ItemFilter.tsx` | Filtermöglichkeiten |
| `ItemSort.tsx` | Sortierung |
| `ItemImagePicker.tsx` | Auswahl und Vorschau eines Bildes |
| `items.ts` | Kommunikation mit dem Backend |
| `Item.ts` | TypeScript-Datentyp eines Items |
| `ItemController.java` | REST-Schnittstellen |
| `ItemService.java` | Geschäftslogik und Validierung |
| `ItemRepository.java` | Datenbankzugriffe |
| `Item.java` | Datenmodell |
| `ImageService.java` | Verarbeitung der Bilddaten |
| `ItemRequest.java` | Entgegennahme der Anfragedaten |
| `ItemResponse.java` | Rückgabe der Item-Daten |

## 3. Frontend – MyItemsPage.tsx

Die Seite verwaltet den Zustand der eigenen Kleidungsstücke mit React-Hooks.

Dazu gehören:
- Geladene Items
- Lade- und Fehlerzustände
- Aktuell bearbeitetes Item
- Geöffnete Formulare
- Filter- und Sortiereinstellungen
- Aktuelle Seite der Anzeige

### Wichtige Funktionen

| Funktion | Beschreibung |
|---|---|
| `loadItems()` | Lädt die eigenen Kleidungsstücke. |
| `handleSave()` | Erstellt oder aktualisiert ein Item. |
| `handleEdit()` | Öffnet ein Item zur Bearbeitung. |
| `handleDelete()` | Löscht ein Item nach Bestätigung. |
| `handleReset()` | Setzt die Filter zurück. |
| `handleCancel()` | Bricht die Bearbeitung ab. |

Die Anzeige ist in wiederverwendbare Komponenten aufgeteilt. Dadurch bleiben Formular, Filter, Sortierung und Item-Darstellung voneinander getrennt.

## 4. Datenmodell

Ein Item enthält unter anderem folgende Eigenschaften:

| Attribut | Beschreibung |
|---|---|
| `id` | Eindeutige ID |
| `name` | Name des Kleidungsstücks |
| `category` | Hauptkategorie |
| `subCategory` | Unterkategorie |
| `color` | Farbe |
| `season` | Geeignete Jahreszeit |
| `occasion` | Geeigneter Anlass |
| `price` | Preis |
| `description` | Optionale Beschreibung |
| `borrowed` | Kennzeichnet ein ausgeliehenes Kleidungsstück |

Zusätzlich können Bilddaten gespeichert werden.

## 5. Backend

Der `ItemController` stellt die REST-Endpunkte bereit.

Der `ItemService` übernimmt die Geschäftslogik und prüft unter anderem die Eigentumsverhältnisse eines Items.

Das `ItemRepository` übernimmt die Datenbankzugriffe.

Der `ImageService` verarbeitet die Bilddaten. Bilder werden separat gespeichert und über einen eigenen Endpunkt bereitgestellt.

## 6. Kommunikation mit dem Backend

| HTTP-Methode | Endpunkt | Beschreibung |
|---|---|---|
| GET | `/api/items/mine` | Eigene Items abrufen |
| GET | `/api/items/mine/filter` | Items filtern und sortieren |
| POST | `/api/items` | Neues Item erstellen |
| PUT | `/api/items/{id}` | Item bearbeiten |
| DELETE | `/api/items/{id}` | Item löschen |
| GET | `/api/items/{id}/image` | Bild abrufen |

Für das Erstellen und Bearbeiten wird `multipart/form-data` verwendet. Dadurch können die Item-Daten und eine optionale Bilddatei gemeinsam übertragen werden.

Beim Bearbeiten kann zusätzlich der Parameter `removeImage` übergeben werden, um ein vorhandenes Bild zu entfernen.

## 7. Filterung und Sortierung

Die Kleidungsstücke können anhand verschiedener Eigenschaften gefiltert werden:

- Kategorie
- Farbe
- Jahreszeit
- Anlass
- Ausleihstatus

Zusätzlich kann nach Name, Kategorie, Farbe oder Preis sortiert werden.

Die Filter- und Sortierwerte werden als Query-Parameter an das Backend übergeben.

Die Seitennavigation der eigenen Item-Übersicht wird im Frontend umgesetzt. Dabei werden jeweils neun Items angezeigt.

## 8. Bilder

Die Bilder werden nicht direkt in den JSON-Responses übertragen.

Stattdessen liefert das Backend eine separate Bild-URL. Das Frontend ruft die Bilddaten bei Bedarf über den entsprechenden Endpunkt ab.

Dadurch bleiben die normalen Item-Abfragen übersichtlich und die Bilddaten müssen nicht bei jeder Anfrage erneut übertragen werden.

## 9. Architekturentscheidungen

**Feste Kategorien und Eigenschaften:**  
Kategorien, Unterkategorien, Jahreszeiten und Anlässe werden über Enums definiert. Dadurch werden einheitliche Werte sichergestellt.

**Deutsche Anzeigenamen:**  
Die technischen Werte bleiben im Backend unverändert. Die Übersetzung der sichtbaren Bezeichnungen erfolgt im Frontend über `itemOptions.ts`.

**Separate Bildverarbeitung:**  
Bilddaten werden unabhängig von den übrigen Item-Informationen verarbeitet und abgerufen.

**Benutzerbezogener Zugriff:**  
Ein Benutzer darf nur eigene Kleidungsstücke bearbeiten oder löschen. Der Zugriff auf fremde Kleiderschränke wird gesondert über die Freundschaftsverwaltung geregelt.

**Optionale Bilder:**  
Kleidungsstücke können auch ohne Bild erstellt werden.
