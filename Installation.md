# Installation

Die folgenden Befehle gehören in die FHEM-Befehlszeile. Sie installieren den
freigegebenen Stand aus dem stabilen Updatekanal.

## 1. Vorbereiten

Prüfe die [Voraussetzungen und Sicherheit](Voraussetzungen-und-Sicherheit)
und sichere deine FHEM-Installation einschließlich CMS-Daten und Medien.

## 2. Updatequelle hinzufügen und laden

```text
update add https://raw.githubusercontent.com/stapetz/fhem-cms/main/controls_fhem-cms.txt
update all https://raw.githubusercontent.com/stapetz/fhem-cms/main/controls_fhem-cms.txt
shutdown restart
```

Die Controls-Datei lädt FHEM-Modul und zusammengehörige Frontenddateien.
fhem-cms läuft direkt in der bestehenden FHEM-/FHEMWEB-Installation; es werden
keine zusätzliche Datenbank, kein eigener Webserver und kein weiterer
Node-/Backend-Server eingerichtet. Direktes Aktualisieren einer einzelnen
`.pm`-Datei lässt die benötigten Browserdateien außen vor.

## 3. CMS-Device anlegen

Nach dem Neustart:

```text
define CMS fhemcms
```

`CMS` ist der frei gewählte FHEM-Name des Devices. Verwende den Namen auch in
den Befehlen dieser Anleitung, wenn du einen anderen wählst. Speichere die
FHEM-Konfiguration anschließend wie gewohnt.

## 4. CMS öffnen

- **CMS starten** öffnet den Editor.
- **Zeige Homepage** öffnet die veröffentlichte Seite.
- `get CMS url` zeigt den Homepagepfad.

Starte mit [Erste Schritte](Erste-Schritte) und wähle Geräte und Readings aus,
die in deiner Installation vorhanden sind.

## Wenn bereits Daten vorhanden sind

Eine erneute Definition ist kein Reparaturweg für ein vorhandenes CMS.
Fehlen Seiten oder werden Daten nicht geladen, sichere zuerst den Bestand und
lies [Sicherungen und Umstellung](Sicherungen-und-Umstellung), bevor du
Änderungen oder Löschungen ausführst.

[Updates](Updates-und-Versionen) · [Fehlerhilfe](Fehlerhilfe-und-FAQ)
