
***
# OctoAPI Klassen
## OctoPrint_API
#### Attribute
private
- _config : Dict
- _session : Session

#### Methoden
Konstruktor
- __init __(self)
   * does: lädt und definiert die _config, deklariert das _session-Attribut

public
- check_response(self, res, code, transform=False)
   * does: überprüft den Statuscode und transformiert falls gewünscht das response-Objekt in ein Dictionary
   * returns: Response-Objekt / Response-Dictionary

- config(self)
   * returns: Config-Dictionary

- get(self, **kwargs)
   * does: stellt ein HTML-Get-Request an die OctoPrint API, in den **kwargs sind die relative URL, der erwartete Statuscode und die Request-Parameter enthalten, die Basis-URL und der API-Key stehen im _config-Attribut
   * returns: Response-Objekt

- key(self)
   * returns: API-Key-String

- post(self, **kwargs)
   * does: stellt ein HTML-Post-Request an die OctoPrint API, in den **kwargs sind die relative URL, der erwartete Statuscode und die Request-Daten enthalten, die Basis-URL und der API-Key stehen im _config-Attribut
   * returns: Response-Objekt

- session(self, content_type="application/json")
   * does: erstellt (falls noch nicht vorhanden) eine Request-Session und gibt sie zurück
   * returns: Request-Session

- url(self)
   * returns: Basis-API-URL

private
- _load_config(self)
   * does: lädt die .octoapi.conf aus dem Homeverzeichnis des Benutzers

* Wer Fehler findet darf sie behalten *