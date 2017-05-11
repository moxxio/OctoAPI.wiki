# OctoAPI Funktionen
## retrieve(**kwargs) und issue(**kwargs)
Bis auf wenige Einzelfälle greift im OctoAPI-Skript jede get- bzw. post-Funktion auf die retrieve- bzw. issue-Funktion zurück. Der Parameter kwargs ist dabei ein Dictionary, das alle erforderlichen Daten für einen HTML-Request enthält. Der API-Key und die API-URL bilden hierbei eine Ausnahme: Sie sind nicht in den kwargs enthalten, sondern werden von dem OctoPrint_API-Objekt aus der .conf-Datei eingelesen. Das wurde absichtlich so implementiert, um bequemer mit OctoPrint_API-Objekten arbeiten zu können.

#### retrieve(**kwargs)
- parameters: kwargs, erforderliche Daten für einen HTML-GET-Request
- does: erstellt ein OctoPrint_API-Objekt und ruft dessen get()-Funktion auf
- returns: ein Dictionary, indem angeforderten OctoPrint Informationen enthalten sind

#### issue(**kwargs)
- parameters: kwargs, erforderliche Daten für einen HTML-POST-Request
- does: erstellt ein OctoPrint_API-Objekt und ruft dessen post()-Funktion auf
- returns: wenn möglich ein Dictionary, indem Befehlsinformationen enthalten sind

## OctoPrint Versionsinformationen
#### get_version_dict()
- parameters: keine
- returns: ein Dictionary, indem die OctoPrint Versionsinformationen enthalten sind

## OctoPrint Druckerverbindung
#### get_connection_dict()
- parameters: keine
- returns: ein Dictionary, indem die OctoPrint Druckerverbindungsinformationen enthalten sind

#### post_connect(**kwargs)
- parameters: kwargs, mögliche Einträge:
   * port: optional, wenn nicht angegeben wird die portPreference-Variable oder Autodetektion verwendet
   * baudrate: optional, wenn nicht angegeben wird die baudratePreference-Variable oder Autodetekion genutzt
   * printerProfile: optional, wenn nicht angegeben wird das aktuelle Profil verwendet
   * save: optional, bei 'True' wird der angegebene Port und die angegebene Baudrate als Preference gesetzt, default=False
   * autoconnect: optional, wenn gesetzt verbindet sich OctoPrint im Startup automatisch mit dem Drucker
- does: befiehlt OctoPrint, sich mit dem Drucker mit den übergebenen Parametern zu verbinden
- returns: nichts

#### post_connection(**kwargs) - Oberfunktion
Die post_connection-Funktion kann generell benutzt werden, um jegliche post-Verbindungsanfragen zu stellen. Alle anderen post-Verbindungsfunktion rufen die post_connection-Oberfunktion auf. Die post_connection-Funktion ruft wiederum die issue-Funktion auf.
- parameters: kwargs, mögliche Einträge: siehe [hier](http://docs.octoprint.org/en/master/api/connection.html#issue-a-connection-command)
- does: allgemeine post-Verbindungsanfrage an das OctoPrint gemäß dem/den Parameter(n)
- returns: nichts

#### post_disconnect()
- parameters: keine
- does: befiehlt OctoPrint, sich von dem verbundenen Drucker zu trennen
- returns: nichts

#### post_fake_ack()
- parameters: keine
- does: gaukelt OctoPrint eine Bestätigungsnachricht vor, falls eine verloren gehen sollte
- returns: nichts

## OctoPrint Dateioperationen
#### get_files_dict(recursive = False, path = "")
- parameters: recursive, path
   * recursive: optional, falls gesetzt werden alle Unterordner rekursiv durchlaufen, default = False
   * path: optional, falls angegeben wird die Abfrage im angegebenen Pfad gestartet, **dem Pfad muss ein "/" vorangestellt sein**, kann auch auf eine einzelne Datei zeigen, default=""
- returns: ein Dictionary, indem die angeforderten Pfad- bzw. Dateiinformationen enthalten sind

#### post_copy(file, destination)
- parameters: file, destination
   * file: Pfad zur Datei, die kopiert werden soll
   * destination: Zieldateipfad
- does: kopiert die angegebene Datei in den Zieldateipfad
- returns: "Created"-Response-Objekt

#### post_move(file, destination)
- parameters: file, destination
   * file: Pfad zur Datei, die verschoben werden soll
   * destination: Zieldateipfad
- does: verschiebt die angegebene Datei in den Zieldateipfad
- returns: "Created"-Response-Objekt

#### post_select_file(file, start_print = False)
- parameters: file, start_print
   * file: Pfad zur Datei, die ausgewählt werden soll
   * start_print: optional, wenn gesetzt startet der Druck der ausgewählten Datei, default=False
- does: lädt eine Datei in die Vorwahl, die z.B. gedruckt werden kann
returns: nichts

## Octoprint Joboperationen
#### get_job_dict()
- parameters: keine
- returns: ein Dictionary, das alle Jobinformationen enthält

#### post_job(**kwargs) - Oberfunktion
Die post_job-Funktion kann generell benutzt werden, um jegliche post-Jobanfragen zu stellen. Alle anderen post-Jobfunktion rufen die post_job-Oberfunktion auf. Die post_job-Funktion ruft wiederum die issue-Funktion auf.
- parameters: kwargs, mögliche Einträge: siehe [hier](http://docs.octoprint.org/en/master/api/job.html#issue-a-job-command)
- does: allgemeine post-Jobanfrage gemäß dem/den Parameter(n)
- returns: nichts

#### post_start()
- parameters: keine
- does: startet den Druck der aktuell ausgewählten Datei
- returns: nichts