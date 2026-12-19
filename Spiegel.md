# Digitaler Spiegel

## 1. Überblick

Der digitale Spiegel ermöglicht es Benutzern, ihre Kamera innerhalb der Webanwendung zu öffnen und ihr Outfit über eine Live-Videoansicht zu betrachten.

Zusätzlich werden zufällig ausgewählte Zitate angezeigt.

## 2. Beteiligte Dateien

| Datei | Verantwortlichkeit |
|---|---|
| `spiegel.tsx` | Kamerasteuerung, Videoanzeige und Anzeige der Zitate |
| `_spiegel.scss` | Gestaltung der Spiegel-Seite |
| `quotes.json` | Speicherung der verfügbaren Zitate |
| `App.tsx` | Einbindung der Spiegel-Seite |
| `Header.tsx` | Navigation zur Spiegel-Seite |

## 3. Frontend – spiegel.tsx

Die Implementierung verwendet verschiedene React-Hooks zur Verwaltung der Kamera und der Benutzeroberfläche.

| React-Hook | Verwendung |
|---|---|
| `useState()` | Verwaltung des Kamerastatus, der Fehlermeldungen und des aktuellen Zitats |
| `useRef()` | Referenz auf das Videoelement und den MediaStream |
| `useEffect()` | Laden eines Zitats und Beenden des Kamerastreams beim Verlassen der Seite |

### Wichtige Funktionen

| Funktion | Beschreibung |
|---|---|
| `kameraOeffnen()` | Fordert den Kamerazugriff an und startet die Live-Videoübertragung. |
| `kameraSchliessen()` | Beendet den Kamerastream und gibt die Kamera frei. |
| `loadQuote()` | Lädt die JSON-Datei und wählt ein zufälliges Zitat aus. |

## 4. Kamerazugriff

Der Kamerazugriff erfolgt über die MediaDevices-API des Browsers:

```typescript
navigator.mediaDevices.getUserMedia({
    video: true,
    audio: false
});
```

Nach erfolgreicher Freigabe wird der MediaStream dem HTML-Videoelement zugewiesen.

Der Kamerastatus wird über drei Zustände verwaltet:

- `aus`
- `startet`
- `an`

Falls der Kamerazugriff verweigert wird, erscheint eine Fehlermeldung.

## 5. Anzeige der Zitate

Die Zitate werden aus der Datei `public/data/quotes.json` mithilfe von `fetch()` geladen.

Anschließend wird über `Math.random()` ein zufälliges Zitat ausgewählt und angezeigt.

## 6. Architekturentscheidung

Die Kamerafunktion wird vollständig im Frontend umgesetzt. Eine Kommunikation mit dem Spring-Boot-Backend oder der Datenbank ist dafür nicht erforderlich.

Die Kamerabilder werden weder an das Backend übertragen noch dauerhaft gespeichert.

Beim Schließen der Kamera oder Verlassen der Seite werden die MediaStream-Tracks beendet, damit die Kamera nicht unnötig aktiv bleibt.