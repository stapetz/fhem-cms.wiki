# Editor, Entwurf und Veröffentlichung

## Drei Ansichten

| Ansicht | Was du siehst |
|---|---|
| Homepage | Den veröffentlichten Live-Stand. |
| Bearbeitungsmodus | Den Entwurf mit Werkzeugen zum Ändern. |
| Vorschau | Den Entwurf ohne Editorwerkzeuge. |

Ein CMS-Device besitzt einen gemeinsamen Entwurf. Wenn mehrere Personen oder
Browser ihn bearbeiten, Änderungen nacheinander durchführen und Konflikt-
Hinweise beachten.

## Die Menüs

| Menü | Aufgaben |
|---|---|
| **Datei** | Veröffentlichen oder verwerfen, Sicherungen öffnen, Medien verwalten. |
| **Bearbeiten** | Seiten- und Darstellungseinstellungen öffnen. |
| **Einfügen** | Geräte oder Widgets hinzufügen. |
| **Ansicht** | Vorschau, Rasteranzeige und automatische Anordnung steuern. |

Die Navigation wird direkt über ihr Bearbeitungswerkzeug angepasst. Details
stehen unter [Seiten und Navigation](Seiten-und-Navigation).
Den Einrichtungsassistenten kannst du auch bei vorhandenen Seiten über
**Einfügen → Einrichtungsassistent** erneut öffnen.

## Was wird wann gespeichert?

- **Speichern** im Widgetdialog übernimmt dessen Einstellungen in den Entwurf.
- **Abbrechen** verwirft nicht gespeicherte Dialogänderungen.
- Verschieben und Skalieren werden als Entwurf übernommen.
- **Entwurf veröffentlichen** macht den Entwurf zum Live-Stand. Der bisherige
  Live-Stand bleibt als Sicherung verfügbar.
- **Entwurf verwerfen** entfernt den Entwurf, nicht die Homepage.

Prüfe die Vorschau, Gerätezuordnungen und Links, bevor du veröffentlichst.
Danach die Homepage neu laden.
Die Seitenvorschau kann wie die Seite bedient werden: Dabei können
Geräteaktionen tatsächlich FHEM erreichen. Eine Konfigurationsvorschau im
Widgetdialog sendet dagegen keine Gerätebefehle.

## Aktionen, die sofort gelten

Assetmanager-Aktionen wie Upload, Verschieben, Umbenennen und Löschen gelten
sofort und sind nicht Bestandteil des Seitenentwurfs. Entferne daher zuerst
alle Verwendungen einer Datei, bevor du sie löschst. Siehe
[Gestaltung und Medien](Gestaltung-und-Medien).

## Speichern ohne klare Rückmeldung

Bei Verbindungsabbruch oder Meldung über einen veralteten Stand nicht
wiederholt auf Speichern klicken. Lade den CMS-Zustand erneut und prüfe, ob
die Änderung bereits übernommen wurde.

[Editor und Gruppen](Editor-und-Gruppen) · [Sicherungen](Sicherungen-und-Umstellung)
