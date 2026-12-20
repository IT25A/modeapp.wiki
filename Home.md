
# ModeApp – Projektdokumentation

ModeApp ist eine Webanwendung zur digitalen Verwaltung des eigenen Kleiderschranks. Benutzer können Kleidungsstücke verwalten, eigene Outfits zusammenstellen und automatisch passende Kombinationen generieren lassen. Zusätzlich bietet die Anwendung soziale Funktionen zum Teilen und Ausleihen von Kleidungsstücken.

## 1. Architektur und technische Grundlagen

- [Gesamtarchitektur](Gesamtarchitektur) – Aufbau der Anwendung und verwendete Technologien
- [Schnittstellen](Schnittstellen) – REST-API und Kommunikation zwischen Frontend und Backend
- [Frontend-Aufbau und Code-Style](https://github.com/IT25A/modeapp/wiki/Frontend-Aufbau-und-Codestyle) – Komponenten, Seiten und Entwicklungskonventionen

## 2. Features

- [Benutzerverwaltung](Benutzerverwaltung) – Registrierung und Anmeldung
- [Kleiderschrank](Kleiderschrank) – Kleidungsstücke erstellen, bearbeiten und verwalten
- [Freunde](Freunde) – Benutzer suchen und Freundschaften verwalten
- [Ausleihen](Ausleihen) – Kleidungsstücke zwischen Freunden ausleihen

## 3. Outfit-Kombinationen

Die folgenden Seiten dokumentieren die Erstellung, Verwaltung und automatische Generierung von Outfits:

- [Eigene Kombination erstellen](Eigene-Kombination-erstellen)
- [Gespeicherte Kombinationen](Gespeicherte-Kombinationen)
- [Automatische Outfit-Vorschläge](https://github.com/IT25A/modeapp/wiki/Outfit%E2%80%90Vorschl%C3%A4ge)
- [Backend-Architektur – Kombinationsverwaltung](https://github.com/IT25A/modeapp/wiki/Combination-Backend%E2%80%90Architektur)
- [Automatisierte Backend-Tests](https://github.com/IT25A/modeapp/wiki/Combination-Automatisierte-Backend%E2%80%90Tests)

## 4. Weitere Funktionen

- [Digitaler Spiegel](https://github.com/IT25A/modeapp/wiki/Spiegel) – Live-Kameraansicht und zufällige Zitate

## Grundidee

Die Anwendung verbindet die persönliche Kleiderschrankverwaltung mit der Möglichkeit, Outfits zu planen und Kleidungsstücke mit Freunden zu teilen.

Die einzelnen Features sind im Frontend und Backend getrennt umgesetzt. Die Kommunikation erfolgt über eine REST-API. Persönliche Daten und Aktionen werden dem jeweils angemeldeten Benutzer zugeordnet.
