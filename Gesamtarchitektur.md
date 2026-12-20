
# Gesamtarchitektur

## 1. Überblick

ModeApp ist als Client-Server-Anwendung aufgebaut. Das Frontend stellt die Benutzeroberfläche bereit und kommuniziert über HTTP mit dem Backend. Das Backend übernimmt die Geschäftslogik, die Authentifizierung und den Zugriff auf die Datenbank.

Die Anwendung ist in mehrere fachliche Bereiche unterteilt. Dazu gehören die Benutzerverwaltung, der Kleiderschrank, die Freundesverwaltung, die Ausleihe und die Outfit-Kombinationen.

## 2. Verwendete Technologien

| Bereich | Technologie |
|---|---|
| Frontend | React |
| Programmiersprache Frontend | TypeScript |
| Styling | SCSS |
| Entwicklungsserver und Build | Vite |
| Backend | Java, Spring Boot |
| Datenbank | PostgreSQL |
| Datenbankzugriff | Spring Data JPA |
| Sicherheit | Spring Security |
| Passwort-Hashing | BCrypt |
| Datenbankmigrationen | Flyway |
| Backend-Tests | JUnit, Mockito |

## 3. Projektstruktur

### Frontend

Das Frontend befindet sich unter `frontend/src`.

| Ordner | Verantwortlichkeit |
|---|---|
| `api/` | Kommunikation mit dem Backend |
| `components/` | Wiederverwendbare UI-Komponenten |
| `pages/` | Einzelne Seiten und Features |
| `types/` | TypeScript-Typdefinitionen |
| `constants/` | Gemeinsame Werte und Konfigurationen |
| `styles/` | SCSS-Dateien für die Gestaltung |

Die zentrale Komponente `App.tsx` übernimmt die Navigation zwischen den Seiten und prüft den Anmeldestatus.

### Backend

Das Backend befindet sich unter `backend/src/main/java/com/example/backend`.

| Paket | Verantwortlichkeit |
|---|---|
| `user/` | Benutzerverwaltung und Authentifizierung |
| `item/` | Kleidungsstücke und Bilder |
| `combination/` | Outfit-Kombinationen und Vorschläge |
| `friend/` | Freundschaftsverwaltung |
| `lending/` | Ausleihanfragen und Rückgabe |

Die fachlichen Bereiche verwenden eine mehrschichtige Struktur aus Controllern, Services, Repositories, Entities und DTOs.

## 4. Allgemeiner Datenfluss

```text
Benutzer
   |
   v
React-Frontend
   |
   | HTTP-Anfrage
   v
REST-Controller
   |
   v
Service
   |
   v
Repository
   |
   v
PostgreSQL
```

Der Controller nimmt die Anfrage entgegen und übergibt sie an den zuständigen Service. Dieser führt die Geschäftslogik aus und verwendet bei Bedarf ein Repository für den Datenbankzugriff.

Das Ergebnis wird über ein Response-DTO an das Frontend zurückgegeben.

## 5. Architekturentscheidungen

**Trennung von Frontend und Backend:**  
Die Darstellung und die Geschäftslogik sind voneinander getrennt. Dadurch können beide Bereiche unabhängig weiterentwickelt werden.

**Feature-orientierte Backend-Struktur:**  
Zusammengehörige Klassen liegen im selben fachlichen Paket. Das erleichtert die Orientierung und Wartung.

**DTOs statt direkter Entity-Rückgabe:**  
Die API verwendet eigene Request- und Response-DTOs. Dadurch werden nur die benötigten Informationen übertragen und die Datenbankstruktur bleibt intern.

**Geschäftslogik in Services:**  
Controller enthalten möglichst wenig Logik. Prüfungen und fachliche Abläufe werden in den Services umgesetzt.

**PostgreSQL als zentrale Datenhaltung:**  
Benutzer, Kleidungsstücke, Freundschaften, Ausleihen und Kombinationen werden dauerhaft gespeichert.

## 6. Weiterführende Dokumentation

Die konkrete Kommunikation zwischen den Komponenten wird auf der Seite [Schnittstellen](Schnittstellen) beschrieben.

Die Umsetzung der einzelnen Features ist auf den jeweiligen Feature-Seiten dokumentiert.
