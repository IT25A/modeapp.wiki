<html>
<body>
<!--StartFragment--><h1><span>Backend-Architektur – Kombinationsverwaltung</span></h1><p><span>Die Kombinationsverwaltung verwendet eine mehrschichtige Architektur, um die Verantwortlichkeiten innerhalb des Backends voneinander zu trennen.</span></p>

Klasse | Verantwortlichkeit
-- | --
CombinationController | Bereitstellung der REST-Endpunkte
CombinationService | Geschäftslogik, Validierung und Outfit-Generierung
CombinationRepository | Datenbankzugriffe, Filterung und Pagination
Combination | Datenmodell einer Kombination
CombinationRequest | Entgegennahme von Anfragedaten
CombinationResponse | Rückgabe von Daten an das Frontend

<h2><span>Datenfluss</span></h2><p><span>Frontend → Controller → Service → Repository → PostgreSQL</span></p><p><span>Die Kommunikation zwischen Frontend und Backend erfolgt über HTTP-Anfragen und JSON.</span></p><h2><span>Architekturentscheidung</span></h2><p><span>Durch die Trennung der Verantwortlichkeiten bleibt der Code übersichtlich, wartbar und unabhängig testbar. Die Verwendung von DTOs ermöglicht eine gezielte Übertragung der benötigten Daten zwischen Frontend und Backend.</span></p><p><span>Die Kombinationen werden dauerhaft in PostgreSQL gespeichert.</span></p><!--EndFragment-->
</body>
</html>