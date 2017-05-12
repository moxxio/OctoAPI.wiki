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
- returns: ein Response-Objekt, indem Befehlsinformationen enthalten sind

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
- returns: response-Objekt

#### post_connection(**kwargs) - Oberfunktion
Die post_connection-Funktion kann generell benutzt werden, um jegliche post-Verbindungsanfragen zu stellen. Alle anderen post-Verbindungsfunktion rufen die post_connection-Oberfunktion auf. Die post_connection-Funktion ruft wiederum die issue-Funktion auf.
- parameters: kwargs, mögliche Einträge: siehe [hier](http://docs.octoprint.org/en/master/api/connection.html#issue-a-connection-command)
- does: allgemeine post-Verbindungsanfrage an das OctoPrint gemäß dem/den Parameter(n)
- returns: response-Objekt

#### post_disconnect()
- parameters: keine
- does: befiehlt OctoPrint, sich von dem verbundenen Drucker zu trennen
- returns: response-Objekt

#### post_fake_ack()
- parameters: keine
- does: gaukelt OctoPrint eine Bestätigungsnachricht vor, falls eine verloren gehen sollte
- returns: response-Objekt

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
- returns: response-Objekt

#### post_move(file, destination)
- parameters: file, destination
   * file: Pfad zur Datei, die verschoben werden soll
   * destination: Zieldateipfad
- does: verschiebt die angegebene Datei in den Zieldateipfad
- returns: response-Objekt

#### post_print(file)
- parameters: file
   * file: Pfad zu der Datei, die gedruckt werden soll
- does: wählt die übergebene Datei aus und startet den Druck
- returns: response-Objekt

#### post_select_file(file, start_print = False)
- parameters: file, start_print
   * file: Pfad zur Datei, die ausgewählt werden soll
   * start_print: optional, wenn gesetzt startet der Druck der ausgewählten Datei, default=False
- does: lädt eine Datei in die Vorwahl, die z.B. gedruckt werden kann
returns: response-Objekt

## Octoprint Joboperationen
#### get_completion()
- parameters: keine
- returns: den Druckerstatus in Prozent

#### get_job_dict()
- parameters: keine
- returns: ein Dictionary, das alle Jobinformationen enthält

#### get_printTime()
- parameters: keine
- returns: die Zeit, die der Drucker bereits druckt

#### get_printTimeLeft()
- parameters: keine
- returns: die Zeit, die der Drucker für den Druck vorraussichtlich noch benötigt

#### post_cancel()
- parameters: keine
- does: bricht den aktuellen Druck ab
- returns: response-Objekt

#### post_job(**kwargs) - Oberfunktion
Die post_job-Funktion kann generell benutzt werden, um jegliche post-Jobanfragen zu stellen. Alle anderen post-Jobfunktion rufen die post_job-Oberfunktion auf. Die post_job-Funktion ruft wiederum die issue-Funktion auf.
- parameters: kwargs, mögliche Einträge: siehe [hier](http://docs.octoprint.org/en/master/api/job.html#issue-a-job-command)
- does: allgemeine post-Jobanfrage gemäß dem/den Parameter(n)
- returns: response-Objekt

#### post_pause(action = "pause")
- parameters: action
   * action: optional, spezifiziert die Funktion, mögliche Werte: "pause", "resume", "toggle", default="pause"
- does: je nach Parameter wird der Druck pausiert, fortgesetzt oder zwischen Pause und Druck umgeschalten
- returns: response-Objekt

#### post_restart()
- parameters: keine
- does: startet den aktuellen Druck neu, der Druck muss pausiert sein
- returns: response-Objekt

#### post_start()
- parameters: keine
- does: startet den Druck der aktuell ausgewählten Datei
- returns: response-Objekt

## OctoPrint Logmanagement
#### get_logs_dict()
- parameters: keine
- returns: ein Dictionary, das Daten zu den Logfiles enthält

## OctoPrint Printer-Operationen
#### get_bed_dict()
- parameters: keine
- returns: ein Dictionary, das Daten über das Druckbett enthält

#### get_printer_dict()
- parameters: keine
- returns: ein Dictionary, das Daten über den Druckerstatus enthält

#### get_sd_dict()
- parameters: keine
- returns: ein Dictionary, das Daten über den SD-Kartenstatus enthält

#### get_tool_dict()
- parameters: keine
- returns: ein Dictionary, das Daten über den Extruder enthält

#### is_printing()
- parameters: keine
- returns: bool-Wert, ob der Drucker druckt oder nicht

#### post_bed(**kwargs) - Oberfunktion
Die post_bed-Funktion kann generell benutzt werden, um jegliche post-Bettanfragen zu stellen. Alle anderen post-Bettfunktion rufen die post_bed-Oberfunktion auf. Die post_bed-Funktion ruft wiederum die issue-Funktion auf.
- parameters: keine
- does: allgemeine post-Bettanfrage gemäß dem/den Parameter(n)
- returns: response-Objekt

#### post_command(*args)
- parameters: args
   * args: eine Liste mit .gcode-Befehlen
- does: führt die gegebenen .gcode-Befehle aus
- returns: response-Objekt

#### post_extrude(amount)
- parameters: amount
   * amount: Länge in mm, die extrudiert wird
- does: das ausgewählte Tool extrudiert die Länge Filament in mm, die übergeben wird

#### post_feedrate(factor)
- parameters: factor
   * factor: Faktor in Prozent
- does: setzt den Faktor für die Bewegungsgeschwindigkeit der Achsen
- returns: response-Objekt

#### post_flowrate(factor)
- parameters: factor
   * factor: Faktor in Prozent
- does: setzt den Faktor für die Extrusion
- returns: response-Objekt

#### post_home(*args)
- parameters: args
   * args: optional, die Achsen die auf Home gefahren werden sollen
- does: fährt auf den übergebenen Achsen auf Home, wenn kein Argument übergeben wird, werden alle Achsen auf Home gefahren
- returns: response-Objekt

#### post_init_sd()
- parameters: keine
- does: initialisiert die SD-Karte, um sie zu verwenden
- returns: response-Objekt

#### post_jog(x = 0, y = 0, z = 0, absolute = False, speed = False)
- parameters: x, y, z, absolute, speed
   * x: optional, x-Bewegung in mm, default=0
   * y: optional, y-Bewegung in mm, default=0
   * z: optional, z-Bewegung in mm, default=0
   * absolute: optional, wenn gesetzt werden die Parameter absolut und nicht relativ betrachtet, default=False
   * speed: optional, Bewegungsgeschwindigkeit
- does: fährt den Druckkopf gemäß den übergebenen Werten
- returns: response-Objekt

#### post_offset_bed(offset)
- parameters: offset
   * offset: Bett-Offset
- does: setzt den Offset des Betts
- returns: response-Objekt

#### post_offset_tools(**kwargs)
- parameters: kwargs
   * kwargs: gültige Parameter siehe [hier](http://docs.octoprint.org/en/master/api/printer.html#issue-a-tool-command)
- does: setzt den/die Offset(s) für das/die angebene(n) Tool(s)
- returns: response-Objekt

#### post_offset_tool0(offset)
- parameters: offset
   * offset: Offsetwert
- does: setzt den Offset für das Tool0
- returns: response-Objekt

#### post_printhead(**kwargs) - Oberfunktion
Die post_printhead-Funktion kann generell benutzt werden, um jegliche post-Printheadanfragen zu stellen. Alle anderen post-Printheadfunktionen rufen die post_printhead-Oberfunktion auf. Die post_printhead-Funktion ruft wiederum die issue-Funktion auf.
- parameters: kwargs, mögliche Parameter siehe [hier](http://docs.octoprint.org/en/master/api/printer.html#issue-a-print-head-command)
- does: allgemeine post-Printheadanfrage gemäß dem/den übergebenem/übergebenen Parameter(n)
returns: response-Objekt

#### post_refresh_sd()
- parameters: keine
- returns: response-Objekt

#### post_release_sd()
- parameters: keine
- returns: response-Objekt

#### post_sd(**kwargs) - Oberfunktion
Die post_sd-Funktion kann generell benutzt werden, um jegliche post-SD-Anfragen zu stellen. Alle anderen post-SD-Funktionen rufen die post_sd-Oberfunktion auf. Die post_sd-Funktion ruft wiederum die issue-Funktion auf.
- parameters: kwargs, mögliche Einträge siehe [hier](http://docs.octoprint.org/en/master/api/printer.html#issue-an-sd-command)
- allgemeine post-SD-Anfrage gemäß den Parametern
- returns: response-Objekt 

#### post_select_tool(tool)
- parameters: tool
   * tool: auszuwählendes Tool
- does: wählt das angegebene Tool aus
- returns: response-Objekt

#### post_target_bed(bed)
- parameters: bed
   * bed: Zieltemperatur Bett
- does: heizt das Bett auf die Zieltemperatur
- returns: response-Objekt

#### post_target_tools(**kwargs)
- parameters: kwargs, Beispielparameter:
   * "tool0": 190
   * "tool1": 210
- does: heizt die angegebenen Tools auf die Zieltemperatur
- returns: response-Objekt

#### post_target_tool0(target)
- parameters: target
   * target: Zieltemperatur
- does: heizt das Tool0 auf die Zieltemperatur
- returns: response-Objekt

#### post_tool(**kwargs) - Oberfunktion
Die post_tool-Funktion kann generell benutzt werden, um jegliche post-Toolanfragen zu stellen. Alle anderen post-tool-Funktionen rufen die post_tool-Oberfunktion auf. Die post_tool-Funktion ruft wiederum die issue-Funktion auf.
- parameters: kwargs: mögliche Parameter siehe [hier](http://docs.octoprint.org/en/master/api/printer.html#issue-a-tool-command)
- does: allgemeine post-Toolanfrage gemäß den Parametern

## OctoPrint Printerprofil-Operationen
#### get_printerprofiles_dict()
- parameters: keine
- returns: ein Dictionary, das Daten über alle Profile enthält

#### post_printerprofile(**kwargs)
- parameters: kwargs
   * kwargs: mögliche Einträge siehe [hier](http://docs.octoprint.org/en/master/api/printerprofiles.html#add-a-new-printer-profile)
- does: fügt ein neues Profil mit den übergebenen Einstellungen hinzu
- returns: response-Objekt

## OctoPrint Einstellungen
#### get_setting_dict()
- parameters: keine
- returns: ein Dictionary, das Daten über Einstellungen enthält

#### post_settings(**kwargs) - Oberfunktion
Die post_settings-Funktion kann generell benutzt werden, um jegliche post-Einstellungsanfragen zu stellen. Alle anderen post-setting-Funktionen rufen die post_setting-Oberfunktion auf. Die post_setting-Funktion ruft wiederum die issue-Funktion auf.
- parameters: kwargs: mögliche Einträge siehe [hier](http://docs.octoprint.org/en/master/api/settings.html#save-settings)
- does: ändert die Einstellungen anhand der übergebenen Parametern
- returns: response-Objekt

## OctoPrint System
#### get_systemCommands_dict(source = "")
- parameters: source
   * source: optional, gibt nur die Kommandos aus der gegebenen Kategorie aus
- returns: ein Dictionary mit den konfigurierten Systemkommandos

## OctoPrint Benutzer
#### get_users_dict()
- parameters: keine
- returns: ein Dictionary mit allen gespeicherten Benutzern

*Wer Fehler findet, darf sie behalten ;)*