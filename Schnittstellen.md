
# Schnittstellen – Kommunikation zwischen Frontend und Backend

## 1. Überblick

Frontend und Backend kommunizieren über eine REST-API. Die Endpunkte beginnen mit `/api/`.

Die Kommunikation erfolgt hauptsächlich über JSON. Für das Erstellen und Bearbeiten von Kleidungsstücken mit Bildern wird `multipart/form-data` verwendet.

Die HTTP-Anfragen werden im Frontend in eigenen API-Modulen gekapselt. Das Backend stellt die entsprechenden Endpunkte über Spring-Controller bereit.

## 2. Authentifizierung

Die Anwendung verwendet HTTP Basic Authentication.

Nach erfolgreicher Anmeldung wird der Authorization-Header im Frontend gespeichert. Geschützte Anfragen senden diesen Header automatisch mit.

Das Backend ermittelt den angemeldeten Benutzer über Spring Security und das übermittelte Authentifizierungsmerkmal.

## 3. API-Endpunkte

### Benutzerverwaltung

| Methode | Endpunkt | Beschreibung |
|---|---|---|
| POST | `/api/auth/register` | Benutzer registrieren |
| GET | `/api/users/me` | Eigenes Benutzerprofil abrufen |
| GET | `/api/users/search?username=...` | Benutzer suchen |

### Kleidungsstücke

| Methode | Endpunkt | Beschreibung |
|---|---|---|
| GET | `/api/items/mine` | Eigene Kleidungsstücke abrufen |
| GET | `/api/items/mine/filter` | Kleidungsstücke filtern und sortieren |
| POST | `/api/items` | Kleidungsstück erstellen |
| PUT | `/api/items/{id}` | Kleidungsstück bearbeiten |
| DELETE | `/api/items/{id}` | Kleidungsstück löschen |
| GET | `/api/items/{id}/image` | Bild eines Kleidungsstücks abrufen |
| GET | `/api/items/friends/{friendId}` | Kleiderschrank eines Freundes abrufen |

### Freundschaften

| Methode | Endpunkt | Beschreibung |
|---|---|---|
| POST | `/api/friends/requests` | Freundschaftsanfrage senden |
| GET | `/api/friends/requests/received` | Eingehende Anfragen abrufen |
| GET | `/api/friends/requests/sent` | Gesendete Anfragen abrufen |
| PATCH | `/api/friends/requests/{id}/accept` | Anfrage annehmen |
| PATCH | `/api/friends/requests/{id}/reject` | Anfrage ablehnen |
| GET | `/api/friends` | Bestehende Freunde abrufen |
| GET | `/api/friends/relationships` | Freundschaftsbeziehungen abrufen |
| DELETE | `/api/friends/{id}` | Freundschaft entfernen |

### Ausleihen

| Methode | Endpunkt | Beschreibung |
|---|---|---|
| POST | `/api/loans` | Ausleihe anfragen |
| GET | `/api/loans/received` | Eingehende Anfragen abrufen |
| GET | `/api/loans/sent` | Eigene Anfragen abrufen |
| PATCH | `/api/loans/{id}/accept` | Anfrage annehmen |
| PATCH | `/api/loans/{id}/reject` | Anfrage ablehnen |
| PATCH | `/api/loans/{id}/return` | Rückgabe bestätigen |
| PATCH | `/api/loans/{id}/cancel` | Anfrage stornieren |

### Outfit-Kombinationen

Die Endpunkte für Kombinationen sind auf den bestehenden Seiten dokumentiert:

- [Eigene Kombination erstellen](https://github.com/IT25A/modeapp/wiki/Eigene-Kombination-erstellen)
- [Gespeicherte Kombinationen](https://github.com/IT25A/modeapp/wiki/Gespeicherte-Kombinationen)
- [Automatische Outfit-Vorschläge](https://github.com/IT25A/modeapp/wiki/Outfit%E2%80%90Vorschl%C3%A4ge)
- [Backend-combination](https://github.com/IT25A/modeapp/wiki/Combination-Backend%E2%80%90Architektur)

## 4. Übertragungsformate

| Format | Verwendung |
|---|---|
| JSON | Benutzer, Items, Freundschaften, Ausleihen und Kombinationen |
| Multipart/Form-Data | Erstellen und Bearbeiten von Items mit optionalen Bildern |
| Binärdaten | Abrufen gespeicherter Item-Bilder |

Bei der Übertragung von Kleidungsstücken werden die Textinformationen und eine optionale Bilddatei gemeinsam übertragen.

Bilder werden separat über einen eigenen Endpunkt abgerufen und nicht bei jeder Item-Abfrage vollständig mitgeliefert.

## 5. Verantwortlichkeiten der Schnittstellen

### Frontend

Die API-Module unter `frontend/src/api/` kapseln die HTTP-Kommunikation.

| Datei | Verantwortlichkeit |
|---|---|
| `auth.ts` | Anmeldung und Authentifizierungsdaten |
| `users.ts` | Benutzersuche |
| `items.ts` | Kleidungsstücke und Bilder |
| `friends.ts` | Freundschaftsverwaltung |
| `loans.ts` | Ausleihanfragen |

### Backend

Die Controller unter `backend/src/main/java/com/example/backend/` stellen die REST-Endpunkte bereit.

Die zugehörigen Services übernehmen die Geschäftslogik und die Repositories den Datenbankzugriff.

## 6. Wichtige Schnittstellenentscheidungen

**HTTP-Methoden:**  
GET wird zum Abrufen, POST zum Erstellen, PUT zum Aktualisieren, PATCH für Statusänderungen und DELETE zum Löschen verwendet.

**DTOs:**  
Request- und Response-DTOs definieren die Daten, die zwischen Frontend und Backend ausgetauscht werden.

**Benutzeridentität:**  
Der angemeldete Benutzer wird serverseitig über Spring Security ermittelt. Das Frontend kann dadurch nicht einfach eine fremde Benutzer-ID als eigene Identität vorgeben.

**Technische Werte:**  
Kategorien, Jahreszeiten und Status werden über festgelegte technische Werte übertragen. Die deutsche Darstellung erfolgt im Frontend.

**Fehlerbehandlung:**  
Das Backend verwendet HTTP-Statuscodes zur Kennzeichnung von Fehlern. Das Frontend prüft die Antworten und zeigt entsprechende Fehlermeldungen an.
