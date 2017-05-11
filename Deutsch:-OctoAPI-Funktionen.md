# OctoAPI Funktionen
## retrieve(**kwargs) und issue(**kwargs)
Bis auf wenige Einzelfälle greift im OctoPI-Skript jede get- bzw. post-Funktion auf die retrieve- bzw. issue-Funktion zu. Der Parameter kwargs ist ein Dictionary, das alle erforderlichen Daten für einen HTML-Request enthält. Der API-Key und die API-URL bilden hierbei eine Ausnahme: Sie sind nicht in den kwargs enthalten, sondern werden von dem OctoPrint_API-Objekt aus der .conf-Datei eingelesen. Das wurde absichtlich so implementiert, um bequemer mit OctoPrint_API-Objekten arbeiten zu können.

### retrieve(**kwargs)
- parameters: kwargs, erforderliche Daten für einen HTML-GET-Request
- returns: ein Dictionary, indem angeforderten OctoPrint Informationen enthalten sind

### issue(**kwargs)
- parameters: kwargs, erforderliche Daten für einen HTML-POST-Request
- returns: wenn möglich ein Dictionary, indem Befehlsinformationen enthalten sind

## OctoPrint Versionsinformationen
#### get_version_dict()
- parameters: keine
- returns: ein Dictionary, indem die OctoPrint Versionsinformationen enthalten sind

## OctoPrint Druckerverbindung
#### get_connection_dict()
- parameters: keine
- returns: ein Dictionary, indem die OctoPrint Druckerverbindungsinformationen enthalten sind

#### post_