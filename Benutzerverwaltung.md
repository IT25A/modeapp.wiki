
# Feature: Benutzerverwaltung

## 1. Überblick

Die Benutzerverwaltung ermöglicht die Registrierung und Anmeldung in ModeApp.

Jeder Benutzer erhält ein eigenes Konto. Die persönlichen Kleidungsstücke und Outfit-Kombinationen werden diesem Konto zugeordnet.

Ohne erfolgreiche Anmeldung sind die geschützten Bereiche der Anwendung nicht erreichbar.

## 2. Beteiligte Dateien

| Datei | Verantwortlichkeit |
|---|---|
| `AuthPage.tsx` | Benutzeroberfläche für Registrierung und Anmeldung |
| `App.tsx` | Prüfung des Anmeldestatus und Navigation |
| `api/auth.ts` | Anmeldung und Verwaltung der Zugangsdaten |
| `AuthController.java` | REST-Endpunkt für die Registrierung |
| `AuthService.java` | Registrierungslogik und Validierung |
| `UserController.java` | Abrufen des eigenen Profils |
| `UserService.java` | Benutzerbezogene Geschäftslogik |
| `User.java` | Datenmodell eines Benutzers |
| `UserRepository.java` | Datenbankzugriffe |
| `CustomUserDetailsService.java` | Bereitstellung der Benutzerdaten für Spring Security |
| `SecurityConfig.java` | Sicherheitseinstellungen |

## 3. Frontend

### AuthPage.tsx

Die Komponente stellt die Formulare für Registrierung und Anmeldung bereit.

Bei einer erfolgreichen Anmeldung wird die Anwendung über die Callback-Funktion in `App.tsx` über den neuen Anmeldestatus informiert.

### auth.ts

Das API-Modul übernimmt die Verwaltung der Authentifizierungsdaten.

| Funktion | Beschreibung |
|---|---|
| `login()` | Überprüft die Zugangsdaten über das Backend. |
| `getAuthHeaders()` | Erstellt den Authorization-Header für API-Anfragen. |
| `isAuthenticated()` | Prüft, ob Zugangsdaten gespeichert sind. |
| `clearCredentials()` | Entfernt die gespeicherten Zugangsdaten. |

Die Zugangsdaten werden unter dem Schlüssel `modeapp_auth` im `localStorage` gespeichert.

## 4. Backend

### Registrierung

Der `AuthController` stellt den Registrierungsendpunkt bereit.

Der `AuthService` übernimmt die eigentliche Verarbeitung:

1. Registrierungsdaten entgegennehmen.
2. Eingaben validieren.
3. Prüfen, ob E-Mail-Adresse oder Benutzername bereits existieren.
4. Passwort mit BCrypt hashen.
5. Benutzer in der Datenbank speichern.

### Anmeldung

Die Authentifizierung wird über Spring Security und HTTP Basic umgesetzt.

Der `CustomUserDetailsService` lädt den Benutzer anhand seiner E-Mail-Adresse aus der Datenbank.

Die Passwörter werden mit BCrypt überprüft. Das ursprüngliche Klartextpasswort wird nicht gespeichert.

## 5. Kommunikation mit dem Backend

| HTTP-Methode | Endpunkt | Beschreibung |
|---|---|---|
| POST | `/api/auth/register` | Benutzer registrieren |
| GET | `/api/users/me` | Eigenes Profil abrufen |

Die Registrierung übermittelt die Benutzerdaten als JSON.

Bei der Anmeldung werden die Zugangsdaten über den HTTP-Header `Authorization` übertragen. Das Backend bestätigt die Anmeldung über den Profilabruf.

## 6. Zugriffsschutz

In `SecurityConfig.java` wird festgelegt, welche Endpunkte öffentlich erreichbar sind.

- `/api/auth/register` ist ohne Anmeldung erreichbar.
- Alle anderen API-Endpunkte erfordern eine erfolgreiche Authentifizierung.

Der angemeldete Benutzer wird über das Spring-Security-Objekt `Authentication` ermittelt.

## 7. Architekturentscheidungen

**HTTP Basic Authentication:**  
Für das Projekt wird HTTP Basic verwendet. Dadurch ist kein eigener JWT-Token-Lebenszyklus notwendig.

**BCrypt:**  
Passwörter werden vor der Speicherung gehasht. So werden keine Klartextpasswörter in der Datenbank abgelegt.

**Zentrale Authentifizierungsverwaltung:**  
Die Funktionen für Anmeldung und Zugangsdaten befinden sich gesammelt in `auth.ts`.

**Serverseitige Identifizierung:**  
Das Backend ermittelt den aktuellen Benutzer selbst. Dadurch können geschützte Aktionen nicht einfach durch das Übermitteln einer anderen Benutzer-ID ausgeführt werden.
