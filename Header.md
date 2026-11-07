<html>
<body>
<!--StartFragment--><h1>Header und Navigation im React-Frontend</h1><p>Diese Seite dokumentiert den Aufbau des Headers und der Navigationsleiste von Modeapp mit React, TypeScript und Vite. Grundlage sind die erarbeiteten Codeausschnitte und die zuletzt angegebenen Dateipfade. Die Links enthalten derzeit Platzhalter; ein Routing zu Unterseiten ist noch nicht eingerichtet.</p><h2>1. Aufgaben der Dateien</h2><div><div><div>

Datei | Aufgabe
-- | --
frontend/index.html | HTML-Grundgerüst und Einstiegspunkt für Vite. Enthält das Element, in dem React die Anwendung anzeigt.
frontend/src/main.tsx | Einstieg in den React-Code. Verbindet die React-Anwendung mit dem DOM-Element root und rendert die Komponente App.
frontend/src/App.tsx | Oberste Anwendungskomponente. Bindet den Header ein und kann später den wechselnden Seiteninhalt aufnehmen.
frontend/Header.tsx | Wiederverwendbare React-Komponente für den Seitenkopf mit Logo und Navigation.
frontend/navi.css | Gestaltung der Navigationsleiste, ihrer Links und des Logos.
frontend/src/index.css | Globale Gestaltung. Enthielt ursprünglich auch Layoutregeln der Vite-Beispielseite.

</div></div></div><p><code dir="ltr">Header.tsx</code> und <code dir="ltr">navi.css</code> liegen im aktuellen Aufbau direkt in <code dir="ltr">frontend</code>, während <code dir="ltr">App.tsx</code> in <code dir="ltr">frontend/src</code> liegt. Das ist für die relativen Importpfade entscheidend. Eine spätere Ablage unter <code dir="ltr">src/components</code> ist möglich, erfordert aber angepasste Imports.</p><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h3>Relative Importpfade</h3><div><div><div>

Import | Ausgangsdatei | Aufgelöstes Ziel
-- | -- | --
import Header from '../Header'; | frontend/src/App.tsx | frontend/Header.tsx
import './navi.css'; | frontend/Header.tsx | frontend/navi.css

</div></div></div><!--EndFragment-->
</body>
</html>

