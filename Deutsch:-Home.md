# Willkommen auf dem OctoAPI-Wiki!
Hier findest du Informationen zu allen Funktionen und der OctoPrint_API Klasse des Skripts.

Um die OctoPrint API vollständig ausnutzen zu können, ist es hilfreich, sich die offizielle [Dokumentation](http://docs.octoprint.org/en/master/api/index.html) durchzulesen. Obwohl dieses Skript bereits eine breite Auswahl an Funktionen bereitstellt, ist es vielleicht nötig, dass du für deine Zwecke mein Skript modifizieren oder dein eigenes schreiben musst. Generell ist es wahrscheinlich aber einfacher, eine der vielen vorgefertigten Funktionen zu verwenden.

## Grundlegender Aufbau des OctoAPI-Skripts
#### GET-Request
Aufruf einer spezialisierten Funktion
- Aufruf der jeweiligen Oberfunktion (falls vorhanden)
   - Aufruf der retrieve-Funktion
      - Instanziierung der OctoPrint_API-Klasse
      - Aufruf der OctoPrint_API get-Funktion
         - GET-Request erstellen und stellen
         - Antwort überprüfen und die in ein Dictionary transformierte Antwort zurückgeben
      - Rückgabe der get-Rückgabewertes
   - Rückgabe des retrieve-Rückgabewertes
- Rückgabe des Oberfunktionsrückgabewertes

## Generell hilfreiche Internetseiten
Sortiert nach Relevanz:
- http://docs.python-requests.org/en/master/
- http://docs.octoprint.org/en/master/api/index.html
- https://de.wikipedia.org/wiki/HTTP-Statuscode