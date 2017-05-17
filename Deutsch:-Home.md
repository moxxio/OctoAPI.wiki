# Willkommen auf dem OctoAPI-Wiki!
Hier findest du Informationen zu allen Funktionen und der OctoPrint_API Klasse des Skripts.

Um die OctoPrint API vollständig ausnutzen zu können, ist es hilfreich, sich die offizielle [Dokumentation](http://docs.octoprint.org/en/master/api/index.html) durchzulesen. Obwohl dieses Skript bereits eine breite Auswahl an Funktionen bereitstellt, ist es vielleicht nötig, dass du für deine Zwecke mein Skript modifizieren oder dein eigenes schreiben musst. Generell ist es wahrscheinlich aber einfacher, eine der vielen vorgefertigten Funktionen zu verwenden.

## Grundlegender Aufbau des OctoAPI-Skripts
### Vorwort
Manch einer wird sich fragen, warum der Aufbau des Skripts so verschachtelt ist. Das wurde absichtlich so implementiert, da viele Funktionen zusammengefasst werden können, da sie auf die gleiche URL mit dem gleichen Kommando zugreifen. Die Schachtelung erspart somit letztendlich Schreibarbeit und erleichtert die Code-Wartung im Falle einer API-Änderung.

### GET-Request
- Aufruf einer spezialisierten Funktion
   - Aufruf der jeweiligen Oberfunktion (falls vorhanden)
      - Aufruf der retrieve-Funktion
         - Instanziierung der OctoPrint_API-Klasse
         - Aufruf der OctoPrint_API get-Funktion
            - GET-Request erstellen und stellen
            - Antwort überprüfen und die in ein Dictionary transformierte Antwort zurückgeben
         - Rückgabe der get-Rückgabewertes
      - Rückgabe des retrieve-Rückgabewertes
   - Rückgabe des Oberfunktionsrückgabewertes
- Rückgabe der spezielisierten Funktion

#### Beispiel:
- Aufruf get_completion
   - Aufruf get_job_dict
      - Aufruf retrieve
         - Instanziierung der OctoPrint_API-Klasse
         - Aufruf der OctoPrint_API get-Funktion
            - GET-Request erstellen und stellen
            - Antwort überprüfen und die in ein Dictionary transformierte Antwort zurückgeben
         - Rückgabe des Dictionarys
    - Rückgabe des Dictionarys
- Rückgabe des Completion-Wertes aus dem Dictionary

### POST-Request
- Aufruf einer spezialisierten Funktion
   - Aufruf der jeweiligen Oberfunktion (falls vorhanden)
      - Aufruf der issue-Funktion
         - Instanziierung der OctoPrint_API-Klasse
         - Aufruf der OctoPrint_API post-Funktion
            - POST-Request erstellen und stellen
            - Antwort überprüfen und zurückgeben
         - Rückgabe der get-Rückgabewertes
      - Rückgabe des retrieve-Rückgabewertes
   - Rückgabe des Oberfunktionsrückgabewertes
- Rückgabe der spezielisierten Funktion

#### Beispiel:
- Aufruf post_home
   - Aufruf post_printhead
      - Aufruf issue
         - Instanziierung der OctoPrint_API-Klasse
         - Aufruf der OctoPrint_API post-Funktion
            - POST-Request erstellen und stellen
            - Antwort überprüfen und zurückgeben
         - Rückgabe der Response
      - Rückgabe der Response
   - Rückgabe der Response
- Rückgabe der Response
 
## Generell hilfreiche Internetseiten
Sortiert nach Relevanz:
- http://docs.python-requests.org/en/master/
- http://docs.octoprint.org/en/master/api/index.html
- https://de.wikipedia.org/wiki/HTTP-Statuscode

## Noch Fragen oder Probleme?
Bei Fragen oder Problemen könnt ihr gerne Beiträge in die issues-Abteilung posten.

*Wer Fehler findet darf sie behalten ;)*