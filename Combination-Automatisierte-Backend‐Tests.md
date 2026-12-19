<html>
<body>
<!--StartFragment--><h1><span>Automatisierte Backend-Tests</span></h1><h2><span>Ziel</span></h2><p><span>Die automatisierten Tests dienen dazu, die Geschäftslogik der Kombinationsverwaltung zu überprüfen und mögliche Fehler bei zukünftigen Änderungen frühzeitig zu erkennen.</span></p><h2><span>Verwendete Technologien</span></h2><ul><li><p><span>JUnit</span></p></li><li><p><span>Mockito</span></p></li><li><p><span>IntelliJ Code Coverage</span></p></li></ul><p><span>Die Repositories werden mithilfe von Mockito simuliert. Dadurch können die Unit-Tests unabhängig von einer laufenden PostgreSQL-Datenbank ausgeführt werden.</span></p><h2><span>Getestete Funktionalitäten</span></h2><ul><li><p><span>Erstellen, Abrufen, Bearbeiten und Löschen von Kombinationen</span></p></li><li><p><span>Behandlung ungültiger IDs</span></p></li><li><p><span>Überprüfung der Benutzerzugehörigkeit</span></p></li><li><p><span>Pagination und Filterparameter</span></p></li><li><p><span>Automatische Outfit-Generierung</span></p></li><li><p><span>Farbkompatibilität</span></p></li><li><p><span>Ausschluss ausgeliehener Kleidungsstücke</span></p></li></ul><p><span>Die Tests folgen dem Arrange-Act-Assert-Prinzip (AAA).</span></p><h2><span>Bisherige Testergebnisse</span></h2>

Messung | Ergebnis
-- | --
Methoden-Coverage des Combination-Packages | 75 %
Methoden-Coverage des CombinationService | 90 %
Line-Coverage des Combination-Packages | 79 %
Line-Coverage des CombinationService | 86 %


<p><span>Die geforderte Mindestabdeckung von 30 % wurde beim bisherigen Backend-Testlauf überschritten.
</span></p><!--EndFragment-->
</body>
</html>