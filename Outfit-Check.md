<html>
<body>
<!--StartFragment--><h1><span> Outfit Check </span></h1>
<h2><span>Ziel der Funktion</span></h2><p><span>Der Outfit Check unterstützt Benutzer dabei, die Farbharmonie ihrer gespeicherten Outfits zu überprüfen. Dabei werden die Farben der ausgewählten Kleidungsstücke miteinander verglichen und passende Styling-Empfehlungen angezeigt.</span></p><h2><span>Funktionsweise</span></h2><ul><li><p><span>Die Kleidungsstücke einer gespeicherten Kombination werden paarweise auf ihre Farbkompatibilität überprüft.</span></</span></p></li><li><p><span>Neutrale Farben wie Schwarz, Weiß, Grau und Beige gelten als vielseitig kombinierbar.</span></p></li><li><p><span>Identische Farben werden als harmonisch bewertet.</span></p></li><li><p><span>Bei potenziell unpassenden Farbkombinationen wird ein Hinweis mit einem Styling-Tipp angezeigt.</span></p></li></ul><h2><span>Darstellung</span></h2>

Bewertung | Bedeutung
-- | --
 Harmonischer Look | Die Farben passen nach den definierten Farbregeln zusammen.
 Mutiger Farbmix | Einige Farben könnten weniger harmonisch wirken.
 Style-Tipp | Empfehlung zur Verbesserung der Farbkombination.
 Unvollständige Bewertung | Es sind nicht genügend Farbinformationen vorhanden.
<html>
<body>
<!--StartFragment--><h2 data-pm-slice="1 3 []"><span>Technische Umsetzung</span></h2>

Datei | Verantwortlichkeit
-- | --
constants/itemOptions.ts | Definition der verfügbaren Farben
constants/colorRules.ts | Normalisierung der Farben und Prüfung der Farbkompatibilität
components/OutfitCheck.tsx | Wiederverwendbare React-Komponente zur Darstellung der Bewertung
pages/SavedCombinations.tsx | Integration des Outfit Checks in die gespeicherten Kombinationen

<!--EndFragment-->
</body>
</html>
<p><span>Die Bewertung erfolgt clientseitig mit React und TypeScript. 
</span></p><h2><span>Gestaltungsentscheidung</span></h2><p><span>Der Outfit Check dient ausschließlich als Empfehlung. Das Speichern und Bearbeiten von Kombinationen wird durch eine negative Farbbewertung nicht eingeschränkt!</span></p><p><strong><span></p><!--EndFragment-->
</body>
</html>