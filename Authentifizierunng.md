<h1><span>Authentifizierung &amp; Benutzerregistrierung</span></h1><h2><span>1. Überblick</span></h2><p><span>Die Authentifizierung ermöglicht es Benutzern, sich in der Modeapp zu registrieren und anschließend anzumelden.</span></p><p><span>Die Umsetzung besteht aus einem Frontend- und einem Backend-Teil.</span></p><ul><li><p><strong><span>Frontend (React/TypeScript):</span></strong><span> Stellt die Anmelde- und Registrierungsoberfläche bereit und verwaltet die Zugangsdaten.</span></p></li><li><p><strong><span>Backend (Spring Boot):</span></strong><span> Überprüft die Zugangsdaten, registriert neue Benutzer und verwaltet die Authentifizierung.</span></p></li><li><p><strong><span>Passwortsicherheit:</span></strong><span> Passwörter werden vor dem Speichern mit BCrypt gehasht.</span></p></li><li><p><strong><span>Authentifizierung:</span></strong><span> Die Anwendung verwendet HTTP Basic Authentication.</span></p></li></ul><h2><span>2. Backend – Aufbau und Zuständigkeiten</span></h2><p><span>Die Authentifizierung befindet sich im Backend hauptsächlich im Paket </span><code><span>com.example.backend.user</span></code><span>.</span></p><pre><code><span>backend/
└── src/main/java/com/example/backend/
    │
    ├── SecurityConfig.java
    │
    └── user/
        ├── AuthController.java
        ├── AuthService.java
        ├── CustomUserDetailsService.java
        ├── User.java
        ├── UserRepository.java
        │
        └── dto/
            ├── RegisterRequest.java
            └── UserResponse.java</span></code></pre><h3><span>2.1 SecurityConfig.java</span></h3><p><strong><span>Aufgabe:</span></strong><span> Zentrale Konfiguration der Spring-Security-Einstellungen.</span></p><p><span>Die Klasse legt fest, welche Endpunkte öffentlich erreichbar sind und welche eine Authentifizierung benötigen.</span></p><p><span>Aktuelle Einstellungen:</span></p><ul><li><p><code><span>/api/auth/register</span></code><span> ist ohne Anmeldung erreichbar.</span></p></li><li><p><span>Alle anderen Endpunkte erfordern eine Authentifizierung.</span></p></li><li><p><span>HTTP Basic Authentication ist aktiviert.</span></p></li><li><p><span>CSRF ist deaktiviert.</span></p></li><li><p><span>BCrypt wird als PasswordEncoder verwendet.</span></p></li></ul><p><span>Der PasswordEncoder wird als Bean bereitgestellt und kann dadurch in anderen Klassen über Dependency Injection verwendet werden.</span></p><h3><span>2.2 AuthController.java</span></h3><p><strong><span>Aufgabe:</span></strong><span> REST-Endpunkt für die Benutzerregistrierung.</span></p><p><span>Der Controller nimmt die Registrierungsdaten entgegen und übergibt sie an den AuthService.</span></p><p><span>Aktueller Endpunkt:</span></p>
Methode | URL | Beschreibung
-- | -- | --
POST | /api/auth/register | Registriert einen neuen Benutzer

<p><span>Zusätzlich enthält die Datei eine interne Variable:</span></p><pre><code><span>let authorizationHeader: string | null = null;</span></code></pre><p><span>Hier wird der Authorization-Header nach erfolgreicher Anmeldung im Arbeitsspeicher gespeichert.</span></p><p><strong><span>Erstellung des Authorization-Headers</span></strong></p><p><span>Die Zugangsdaten werden im Format </span><code><span>email:password</span></code><span> zusammengefügt und anschließend Base64-kodiert.</span></p><p><span>Der fertige Header sieht folgendermaßen aus:</span></p><pre><code><span>Authorization: Basic &lt;base64-encoded-credentials&gt;</span></code></pre><p><strong><span>Wichtig:</span></strong><span> Base64 ist keine Verschlüsselung. Der Header darf deshalb nur über eine HTTPS-Verbindung übertragen werden.</span></p><p><strong><span>Anmeldeprüfung</span></strong></p><p><span>Beim Aufruf von </span><code><span>login()</span></code><span> wird eine GET-Anfrage an folgenden Endpunkt gesendet:</span></p><pre><code><span>GET /api/users/me</span></code></pre><ul><li><p><span>Bei </span><code><span>401 Unauthorized</span></code><span> oder </span><code><span>403 Forbidden</span></code><span> wird eine Fehlermeldung ausgegeben.</span></p></li><li><p><span>Bei anderen HTTP-Fehlern wird ebenfalls eine Fehlermeldung ausgelöst.</span></p></li><li><p><span>Erst bei erfolgreicher Antwort wird der Authorization-Header gespeichert.</span></p></li></ul><p><span>Der Endpunkt </span><code><span>/api/users/me</span></code><span> muss im Backend vorhanden und für authentifizierte Benutzer erreichbar sein.</span></p><h3><span>3.2 AuthPage.tsx</span></h3><p><strong><span>Aufgabe:</span></strong><span> Benutzeroberfläche für Anmeldung und Registrierung.</span></p><p><span>Die Komponente stellt beide Funktionen auf einer gemeinsamen Seite bereit.</span></p><p><strong><span>Anmeldung:</span></strong></p><ul><li><p><span>Benutzer gibt E-Mail-Adresse und Passwort ein.</span></p></li><li><p><span>Die Funktion </span><code><span>login()</span></code><span> aus </span><code><span>auth.ts</span></code><span> überprüft die Zugangsdaten.</span></p></li><li><p><span>Bei erfolgreicher Anmeldung wird </span><code><span>onLogin()</span></code><span> aufgerufen.</span></p></li><li><p><span>Anschließend wird zur Startseite der Anwendung navigiert.</span></p></li></ul><p><strong><span>Registrierung:</span></strong></p><ul><li><p><span>Benutzer gibt Benutzername, E-Mail-Adresse und Passwort ein.</span></p></li><li><p><span>Die Daten werden an </span><code><span>/api/auth/register</span></code><span> gesendet.</span></p></li><li><p><span>Bei erfolgreicher Registrierung wird anschließend automatisch die Anmeldung durchgeführt.</span></p></li></ul><p><strong><span>Zusätzlich verwaltet die Komponente:</span></strong></p><ul><li><p><span>Formularzustände</span></p></li><li><p><span>Ladezustände</span></p></li><li><p><span>Fehlermeldungen</span></p></li><li><p><span>Wechsel zwischen Anmeldung und Registrierung</span></p></li></ul><h2><span>4. Ablauf der Authentifizierung</span></h2><h3><span>4.1 Registrierung</span></h3><pre><code><span>Benutzer
   |
   v
AuthPage.tsx
   |
   | POST /api/auth/register
   v
AuthController
   |
   v
AuthService
   |
   |-- E-Mail prüfen
   |-- Benutzername prüfen
   |-- Passwort mit BCrypt hashen
   |
   v
UserRepository
   |
   v
Datenbank
   |
   v
UserResponse
   |
   v
Frontend
   |
   v
Automatischer Login</span></code></pre><h3><span>4.2 Anmeldung</span></h3><pre><code><span>Benutzer
   |
   v
AuthPage.tsx
   |
   v
auth.ts
   |
   | GET /api/users/me
   | Authorization: Basic ...
   v
Spring Security
   |
   v
CustomUserDetailsService
   |
   | User anhand der E-Mail suchen
   v
UserRepository
   |
   v
Passwort überprüfen
   |
   |-- Erfolgreich: Zugriff erlauben
   |-- Fehlgeschlagen: 401 Unauthorized
   |
   v
Authorization-Header speichern
   |
   v
Anwendung freischalten</span></code></pre><div><hr></div><h2><span>5. Wie binde ich die Authentifizierung ein?</span></h2><h3><span>5.1 Neue geschützte API-Anfragen erstellen</span></h3><p><span>Wenn ihr im Frontend eine neue API-Funktion implementiert, die einen angemeldeten Benutzer voraussetzt, müsst ihr den Authorization-Header mitsenden.</span></p><p><span>Dafür wird </span><code><span>getAuthHeaders()</span></code><span> aus </span><code><span>auth.ts</span></code><span> verwendet.</span></p><p><span>Beispiel:</span></p><pre><code><span>import { getAuthHeaders } from "./auth";

export async function getSomething() {
    const response = await fetch("/api/example", {
        method: "GET",
        headers: {
            ...getAuthHeaders()
        }
    });

    if (!response.ok) {
        throw new Error("Anfrage fehlgeschlagen.");
    }

    return response.json();
}</span></code></pre><p><strong><span>Wichtig:</span></strong><span> Verwendet immer </span><code><span>getAuthHeaders()</span></code><span> und erstellt nicht in jeder Datei einen eigenen Authorization-Header.</span></p><p><span>Dadurch bleibt die Authentifizierung zentral organisiert.</span></p><h3><span>5.2 Logout einbinden</span></h3><p><span>Für das Abmelden wird folgende Funktion verwendet:</span></p><pre><code><span>import { clearCredentials } from "../api/auth";

function logout() {
    clearCredentials();
    window.location.hash = "#/login";
}</span></code></pre><p><span>Damit werden die im Arbeitsspeicher gespeicherten Zugangsdaten gelöscht.</span></p><h3><span>5.3 Anmeldestatus überprüfen</span></h3><p><span>Um zu überprüfen, ob Zugangsdaten vorhanden sind:</span></p><pre><code><span>import { isAuthenticated } from "../api/auth";

if (isAuthenticated()) {
    // Zugangsdaten sind vorhanden
}</span></code></pre><p><span>Die Funktion prüft lediglich, ob ein Authorization-Header im Arbeitsspeicher gespeichert ist. Sie garantiert nicht, dass die Sitzung auf dem Server noch gültig ist.</span></p><div><hr></div><h2><span>6. Wichtige Hinweise für die Zusammenarbeit</span></h2><ul><li><p><span>Registrierungsanfragen müssen die Felder </span><code><span>username</span></code><span>, </span><code><span>email</span></code><span> und </span><code><span>password</span></code><span> enthalten.</span></p></li><li><p><span>Die E-Mail-Adresse wird gleichzeitig als Benutzername für Spring Security verwendet.</span></p></li><li><p><span>Passwörter werden ausschließlich gehasht in der Datenbank gespeichert.</span></p></li><li><p><span>Für geschützte Frontend-Anfragen muss </span><code><span>getAuthHeaders()</span></code><span> verwendet werden.</span></p></li><li><p><span>Zugangsdaten dürfen nicht in einzelnen Komponenten dupliziert oder unabhängig verwaltet werden.</span></p></li><li><p><span>Neue öffentliche Backend-Endpunkte müssen explizit in </span><code><span>SecurityConfig.java</span></code><span> mit </span><code><span>permitAll()</span></code><span> freigegeben werden.</span></p></li><li><p><span>Neue geschützte Endpunkte benötigen keine zusätzliche Freigabe, solange sie unter die allgemeine Regel </span><code><span>anyRequest().authenticated()</span></code><span> fallen.</span></p></li><li><p><span>Bei Änderungen an Request- oder Response-DTOs müssen Frontend und Backend aufeinander abgestimmt werden.</span></p></li></ul><h2><span>7. Bekannte technische Punkte</span></h2><p><strong><span>HTTP Basic Authentication</span></strong></p><p><span>Die Zugangsdaten werden bei jeder geschützten Anfrage erneut im Authorization-Header übertragen. Deshalb muss HTTPS verwendet werden.</span></p><p><strong><span>Speicherung im Arbeitsspeicher</span></strong></p><p><span>Der Authorization-Header liegt aktuell nur in einer JavaScript-Variablen. Nach einem Neuladen der Seite geht er verloren. Der Benutzer muss sich dann erneut anmelden.</span></p><p><strong><span>Anmelde-Endpunkt</span></strong></p><p><span>Das Frontend verwendet </span><code><span>/api/users/me</span></code><span> zur Überprüfung der Zugangsdaten. Dieser Endpunkt muss im Backend implementiert sein und den angemeldeten Benutzer zurückgeben.</span></p><p><strong><span>Registrierung und automatische Anmeldung</span></strong></p><p><span>Die Registrierung und die Anmeldung sind zwei getrennte Vorgänge. Nach erfolgreicher Registrierung führt das Frontend deshalb zusätzlich </span><code><span>login()</span></code><span> aus.</span></p><div><hr></div><h2><span>8. Zusammenfassung</span></h2><p><span>Die Authentifizierung ist zentral organisiert:</span></p><ul><li><p><code><span>SecurityConfig.java</span></code><span> konfiguriert Spring Security.</span></p></li><li><p><code><span>AuthController.java</span></code><span> stellt den Registrierungsendpunkt bereit.</span></p></li><li><p><code><span>AuthService.java</span></code><span> übernimmt die Registrierungslogik.</span></p></li><li><p><code><span>CustomUserDetailsService.java</span></code><span> lädt Benutzer für Spring Security.</span></p></li><li><p><code><span>RegisterRequest.java</span></code><span> und </span><code><span>UserResponse.java</span></code><span> regeln den Datenaustausch.</span></p></li><li><p><code><span>auth.ts</span></code><span> verwaltet die Authentifizierung im Frontend.</span></p></li><li><p><code><span>AuthPage.tsx</span></code><span> stellt die Anmelde- und Registrierungsoberfläche bereit.</span></p></li></ul><p><span>Neue Frontend-Funktionen sollten die vorhandene Authentifizierung über </span><code><span>getAuthHeaders()</span></code><span> einbinden, damit alle geschützten API-Anfragen einheitlich behandelt werden.</span></p>