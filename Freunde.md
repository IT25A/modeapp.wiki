
# Feature: Freunde

## 1. Überblick

Die Freundesverwaltung ermöglicht es Benutzern, andere Mitglieder der Anwendung zu suchen und Freundschaftsanfragen zu versenden.

Eingehende Anfragen können angenommen oder abgelehnt werden. Bestehende Freundschaften können eingesehen und wieder entfernt werden.

Eine bestätigte Freundschaft ermöglicht außerdem den Zugriff auf den Kleiderschrank des jeweiligen Freundes und bildet die Voraussetzung für das Ausleihen von Kleidungsstücken.

## 2. Beteiligte Dateien

| Datei | Verantwortlichkeit |
|---|---|
| `FriendsPage.tsx` | Benutzeroberfläche der Freundesverwaltung |
| `friends.ts` | Kommunikation mit den Freundschafts-Endpunkten |
| `users.ts` | Suche nach Benutzern |
| `FriendshipController.java` | REST-Schnittstellen |
| `FriendshipService.java` | Geschäftslogik und Validierung |
| `FriendshipRepository.java` | Datenbankzugriffe |
| `Friendship.java` | Datenmodell einer Freundschaft |
| `FriendshipStatus.java` | Status einer Freundschaft |
| `FriendRequest.java` | Request-Daten einer Anfrage |
| `FriendshipResponse.java` | Rückgabe einer Freundschaft |
| `FriendUserResponse.java` | Rückgabe von Benutzerinformationen |

## 3. Frontend – FriendsPage.tsx

Die Seite `FriendsPage` stellt mehrere Bereiche der Freundesverwaltung bereit.

Benutzer können zwischen verschiedenen Ansichten wechseln:

- Bestehende Freunde
- Eingehende Freundschaftsanfragen
- Gesendete Freundschaftsanfragen
- Benutzersuche

Die Daten werden über React-State verwaltet.

### Wichtige Funktionen

| Funktion | Beschreibung |
|---|---|
| `loadData()` | Lädt Freunde und Freundschaftsanfragen. |
| `handleSearch()` | Sucht nach anderen Benutzern. |
| `handleSendRequest()` | Sendet eine Freundschaftsanfrage. |
| `handleAcceptFriend()` | Nimmt eine Anfrage an. |
| `handleRejectFriend()` | Lehnt eine Anfrage ab. |
| `handleRemoveFriend()` | Entfernt eine bestehende Freundschaft. |

Die Kommunikation erfolgt über die API-Module `friends.ts` und `users.ts`.

## 4. Backend

Der `FriendshipController` stellt die REST-Endpunkte für die Freundschaftsverwaltung bereit.

Der `FriendshipService` übernimmt die eigentliche Geschäftslogik. Er prüft beispielsweise, ob eine Anfrage zulässig ist und ob ein Benutzer eine bestimmte Freundschaft bearbeiten darf.

Das Repository übernimmt die Speicherung und Abfrage der Freundschaftsbeziehungen.

### Statusmodell

| Status | Bedeutung |
|---|---|
| `PENDING` | Freundschaftsanfrage wurde versendet und wartet auf eine Entscheidung. |
| `ACCEPTED` | Freundschaft wurde angenommen. |
| `REJECTED` | Freundschaftsanfrage wurde abgelehnt. |

## 5. Kommunikation mit dem Backend

### Benutzersuche

| Methode | Endpunkt | Beschreibung |
|---|---|---|
| GET | `/api/users/search?username=...` | Benutzer suchen |

### Freundschaftsverwaltung

| Methode | Endpunkt | Beschreibung |
|---|---|---|
| POST | `/api/friends/requests` | Anfrage senden |
| GET | `/api/friends/requests/received` | Eingehende Anfragen |
| GET | `/api/friends/requests/sent` | Gesendete Anfragen |
| PATCH | `/api/friends/requests/{id}/accept` | Anfrage annehmen |
| PATCH | `/api/friends/requests/{id}/reject` | Anfrage ablehnen |
| GET | `/api/friends` | Freunde abrufen |
| GET | `/api/friends/relationships` | Beziehungen abrufen |
| DELETE | `/api/friends/{id}` | Freundschaft entfernen |

Beim Versenden einer Anfrage wird die ID des Empfängers als JSON übergeben.

## 6. Zusammenspiel mit anderen Features

Die Freundesverwaltung ist mit dem Kleiderschrank und der Ausleihe verbunden.

**Kleiderschrank:**  
Über `/api/items/friends/{friendId}` können die Kleidungsstücke eines Freundes abgerufen werden. Der Zugriff wird im Backend überprüft.

**Ausleihen:**  
Eine Ausleihe ist nur zwischen Benutzern mit einer bestehenden Freundschaft möglich.

Die Freundschaft wird somit nicht nur für soziale Funktionen verwendet, sondern dient auch als Berechtigungsgrundlage.

## 7. Architekturentscheidungen

**Eigener Datensatz für Freundschaften:**  
Freundschaftsanfragen werden dauerhaft gespeichert. Dadurch kann ihr Status jederzeit nachvollzogen werden.

**Statusmodell:**  
Die Verwendung eines Enums sorgt für klar definierte Zustände einer Freundschaft.

**Zentrale Berechtigungsprüfung:**  
Ob eine Freundschaft besteht, wird im Backend überprüft. Die Anzeige im Frontend allein stellt keine Zugriffsbeschränkung dar.

**Trennung von Benutzersuche und Freundschaftsverwaltung:**  
Die Benutzersuche liegt im `UserController`, während Freundschaftsanfragen und Beziehungen über den `FriendshipController` verwaltet werden.
