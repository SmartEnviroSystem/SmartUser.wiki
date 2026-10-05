Auf dieser Seite finden Sie Informationen und Lösungen zu häufig auftretenden Problemen.

## Der Loginversuch wird mit Status 405 beantwortet

Gegeben: SmartUser wurde deployed und aktiviert (sonst Fehler 404)
Beobachtung: Beim Versuch einen Benutzer einzuloggen (z.B. über die SWAC User-Komponente) kommt der Statuscode 405.

Mögliche Ursachen:
1. Die Anfrage für den Login wird mit der falschen HTTP-Methode versucht. Die Login-Informationen müssen immer über POST gesendet werden.
2. Die Anfrage wird an die falsche URL geschickt. Die URL muss dem folgenden Aufbau folgen: https://localhost:8080/SmartUser/smartuser/performLogin