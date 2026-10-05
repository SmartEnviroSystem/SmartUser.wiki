* Authentifizierung von Benutzern über:
  * LDAP
  * Lokale Datenbank
  * Andere SmartUser-Instanz
* Unterstützung gestaffelter Authentifizierung
  * Erst Anfrage beim Server, danach Lokal oder umgekehrt
  * Übernahme von Benutzerdaten vom LDAP zur lokalen Benutzerdatenbank
* Ein Logout für alle Anwendungen
* Abfrage von Benutzerdaten anderer Benutzer (bei entsprechender Berechtigung)
* Anlegen neuer Benutzer
  * Über WebService
* Ändern von Benutzerdaten (mit Berechtigungsprüfung)
  * Über WebService
* Gruppenbenutzer
  * Benutzer lassen sich Gruppen zuordnen
* Berechtigungsmanagement
  * Resourcenbasierte Berechtigungsprüfung
  * Berechtigungen können für Aktionen eingestellt werden (Zugriff, Anlegen, Bearbeiten)
  * Automatisches Datensatz-Tracking. Es wird erfasst, welche Datensätze vom Benutzer angelegt wurden, damit dieser anschließend entsprechende Rechte darauf hat.