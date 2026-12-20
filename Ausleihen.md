
# Feature: Ausleihen

## 1. Überblick

Das Ausleih-Feature ermöglicht es Benutzern, Kleidungsstücke von Freunden auszuleihen.

Ein Benutzer kann ein Kleidungsstück auswählen und eine Ausleihanfrage mit einem gewünschten Rückgabedatum senden.

Der Eigentümer kann die Anfrage annehmen oder ablehnen. Nach einer erfolgreichen Annahme wird das Kleidungsstück als ausgeliehen markiert. Nach der Rückgabe kann der Eigentümer diese bestätigen.

## 2. Beteiligte Dateien

| Datei | Verantwortlichkeit |
|---|---|
| `LendingPage.tsx` | Benutzeroberfläche und Verwaltung der Ausleihen |
| `loans.ts` | Kommunikation mit dem Backend |
| `LoanRequestController.java` | REST-Schnittstellen |
| `LoanRequestService.java` | Geschäftslogik und Validierung |
| `LoanRequestRepository.java` | Datenbankzugriffe |
| `LoanRequest.java` | Datenmodell einer Ausleihanfrage |
| `LoanStatus.java` | Status einer Ausleihe |
| `CreateLoanRequest.java` | Entgegennahme der Anfragedaten |
| `LoanRequestResponse.java` | Rückgabe der Ausleihdaten |

## 3. Frontend – LendingPage.tsx

Die Seite `LendingPage` stellt die Ausleihverwaltung bereit.

Sie ist in drei Bereiche unterteilt:

- **Ausleihen:** Kleidungsstücke von Freunden auswählen und anfragen.
- **Eingehend:** Anfragen anderer Benutzer bearbeiten.
- **Gesendet:** Eigene Ausleihanfragen einsehen und verwalten.

Beim Ausleihen werden zunächst die Freunde geladen. Nach Auswahl eines Freundes wird dessen Kleiderschrank angezeigt.

Die Kleidungsstücke können zusätzlich gefiltert und sortiert werden.

### Wichtige Funktionen

| Funktion | Beschreibung |
|---|---|
| `loadData()` | Lädt Freunde sowie eingehende und gesendete Anfragen. |
| `handleSelectFriend()` | Lädt den Kleiderschrank eines ausgewählten Freundes. |
| `handleBorrow()` | Erstellt eine Ausleihanfrage. |
| `handleAcceptLoan()` | Nimmt eine Anfrage an. |
| `handleRejectLoan()` | Lehnt eine Anfrage ab. |
| `handleReturn()` | Bestätigt die Rückgabe. |
| `handleCancelLoan()` | Storniert eine eigene Anfrage. |

Die API-Kommunikation wird über `loans.ts` abgewickelt. Für den Zugriff auf Freundeslisten und fremde Kleidungsstücke werden zusätzlich die entsprechenden API-Module verwendet.

## 4. Backend

Der `LoanRequestController` stellt die REST-Endpunkte bereit.

Der `LoanRequestService` übernimmt die Geschäftslogik und überprüft die Voraussetzungen einer Ausleihe.

Dazu gehören unter anderem:

- Existenz des Kleidungsstücks
- Zugehörigkeit des Kleidungsstücks zum Eigentümer
- Bestehende Freundschaft zwischen den Benutzern
- Verfügbarkeit des Kleidungsstücks
- Gültigkeit des Rückgabedatums
- Berechtigung für die jeweilige Statusänderung

Das `LoanRequestRepository` übernimmt die Datenbankzugriffe.

## 5. Kommunikation mit dem Backend

| Methode | Endpunkt | Beschreibung |
|---|---|---|
| POST | `/api/loans` | Ausleihanfrage erstellen |
| GET | `/api/loans/received` | Eingehende Anfragen abrufen |
| GET | `/api/loans/sent` | Eigene Anfragen abrufen |
| PATCH | `/api/loans/{id}/accept` | Anfrage annehmen |
| PATCH | `/api/loans/{id}/reject` | Anfrage ablehnen |
| PATCH | `/api/loans/{id}/return` | Rückgabe bestätigen |
| PATCH | `/api/loans/{id}/cancel` | Anfrage stornieren |

Beim Erstellen einer Anfrage werden die Item-ID und das gewünschte Rückgabedatum als JSON übertragen.

Die Response enthält die Informationen zur Ausleihe, zum Kleidungsstück, zu den beteiligten Benutzern und zum aktuellen Status.

## 6. Statusmodell

Eine Ausleihe kann folgende Zustände besitzen:

| Status | Bedeutung |
|---|---|
| `PENDING` | Anfrage wartet auf eine Entscheidung. |
| `ACTIVE` | Ausleihe wurde angenommen. |
| `REJECTED` | Anfrage wurde abgelehnt. |
| `RETURNED` | Kleidungsstück wurde zurückgegeben. |
| `CANCELLED` | Anfrage wurde storniert. |

Der Status wird im Backend über das Enum `LoanStatus` definiert.

## 7. Ablauf einer Ausleihe

```text
Benutzer wählt einen Freund
          |
          v
Kleiderschrank des Freundes laden
          |
          v
Kleidungsstück auswählen
          |
          v
Ausleihanfrage senden
          |
          v
       PENDING
          |
          v
Eigentümer entscheidet
       /       \
  Annehmen    Ablehnen
      |           |
      v           v
    ACTIVE     REJECTED
      |
      v
Rückgabe bestätigen
      |
      v
   RETURNED
```

Eine noch nicht angenommene Anfrage kann vom anfragenden Benutzer storniert werden.

## 8. Zusammenspiel mit anderen Features

Die Ausleihe baut auf der Freundesverwaltung und dem Kleiderschrank auf.

- Über die Freundesverwaltung werden mögliche Ausleihpartner ermittelt.
- Über den Kleiderschrank werden die verfügbaren Kleidungsstücke geladen.
- Der Ausleihstatus eines Items wird auch bei der Verwaltung und den Outfit-Vorschlägen berücksichtigt.

## 9. Architekturentscheidungen

**Freundschaft als Voraussetzung:**  
Kleidungsstücke können nur zwischen befreundeten Benutzern ausgeliehen werden.

**Eigenständiges Ausleihmodell:**  
Ausleihanfragen werden als eigene Datensätze gespeichert. Dadurch bleibt der Verlauf nachvollziehbar.

**Statusmodell statt Löschen:**  
Anfragen werden nicht einfach entfernt, sondern erhalten einen entsprechenden Status.

**Getrennte Verantwortlichkeiten:**  
Die Anzeige und Bedienung liegen im Frontend. Die Prüfung der Ausleihbedingungen und Statusänderungen erfolgt im Backend.

**Eigentümer entscheidet:**  
Der Eigentümer des Kleidungsstücks entscheidet über Annahme, Ablehnung und Bestätigung der Rückgabe.
