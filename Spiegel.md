# Unterseite: Spiegel

## Funktionalität

Der virtuelle Spiegel ermöglicht es Benutzern, ihre Kleidung direkt über die Kamera ihres Endgeräts zu betrachten.

- Kamera öffnen und schließen
- Kamerabild in Echtzeit anzeigen
- Horizontale Spiegelung des Kamerabildes
- Automatische Deaktivierung der Kamera beim Verlassen der Unterseite

## Technische Umsetzung

Die Kamera wird über die browserseitige MediaDevices API (`getUserMedia()`) angesprochen.

Für die Verwaltung des Kamerastreams werden die React-Hooks `useRef`, `useState` und `useEffect` verwendet.

Durch die CSS-Eigenschaft `transform: scaleX(-1)` wird das Kamerabild horizontal gespiegelt, um das Verhalten eines echten Spiegels nachzubilden.

## Datenschutz

Die Kameraverarbeitung erfolgt lokal im Browser. Es werden keine Aufnahmen gespeichert oder an das Backend übertragen.