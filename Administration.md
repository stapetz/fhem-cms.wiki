# Administration

Die Administration verwaltet CMS-Devices, Datenübertragung und endgültige
Löschung. Normale Seitenänderungen nimmst du im grafischen Editor vor.

![FHEM-CMS Administration](images/handbuch/administration.png)

## Administrationsseite öffnen

Öffne im FHEMWEB-Bereich:

```text
/fhem/fhem-cms/admin.html
```

Passe `/fhem` an den tatsächlich verwendeten FHEMWEB-Pfad an. Im Editor kann
der Menüpunkt **Bearbeiten → Globale FHEM-CMS Administration** erscheinen,
wenn du ihn am CMS-Device freigibst:

```text
attr CMS adminMenu 1
```

Das Attribut zeigt lediglich den Menülink an. Es ist **keine
Zugriffskontrolle**; für die Administration gelten FHEMWEB-Anmeldung und
-Berechtigungen.

## CMS-Konfiguration übertragen

In der Zeile eines CMS-Devices stehen **JSON exportieren** und
**JSON importieren** bereit.

- Export enthält den aktuellen Entwurf, falls vorhanden, sonst den
  veröffentlichten Stand. Medien sind nicht enthalten.
- Import ersetzt nach Bestätigung den Entwurf, nicht die Live-Seite.
- Prüfe den importierten Stand in der Vorschau und veröffentliche ihn erst,
  wenn er passt.
- Vor einem erneuten Import nach einer unklaren Rückmeldung zuerst erneut
  exportieren und den tatsächlichen Zustand prüfen.

Konfigurationsdateien können Gerätenamen, Links, Readings und private
Informationen enthalten. Teile Exporte nicht unbereinigt.

## Assetmanager je CMS verwalten

Bei jedem aktiven, nicht gesperrten CMS öffnet **Assetmanager verwalten**
ein eigenes Popup. Dort stehen erlaubte Dateitypen und Grenzen für Bilder,
Dokumente sowie den Gesamtspeicher. Diese administrativen Optionen sind aus
dem normalen Assetmanager entfernt. Änderungen gelten nur für das gewählte
CMS; Bestätigungen und Fehler im Popup beachten.

## Historische Datenquellen prüfen

Die Administration stellt die ermittelten Logquellen für die Auswahl
historischer Readings bereit. Öffne die Übersicht, um zu prüfen, welche
DbLog- und FileLog-Quellen für Graphen verfügbar sind.

![Übersicht der historischen Logquellen](images/handbuch/log-cache.png)

Wenn ein Gerät oder Reading fehlt, prüfe zuerst, ob es in FHEM aufgezeichnet
wird. Aktualisiere die Übersicht nach Änderungen an den Logquellen und wähle
anschließend das gewünschte Reading im Graph-Widget.

## CMS sicher löschen

> **Purge + Delete ist endgültig.** Es entfernt CMS-Konfiguration, Entwurf,
> Sicherungen und Medien. Eine Wiederherstellung ist nur mit einer passenden
> externen Sicherung möglich.

1. Sichere FHEM-Konfiguration, CMS-Daten und Medien gemeinsam.
2. Prüfe den Namen jedes ausgewählten CMS-Devices und den genannten Umfang.
3. Wähle nur die gewünschten Einträge und starte **Purge + Delete**.
4. Lies die Bestätigung sorgfältig und gib `DELETE` ein.
5. Kontrolliere die angezeigten Einzelergebnisse, bevor du den Bestand erneut
   bearbeitest.

Bei fehlgeschlagenen oder teilweise ausgeführten Vorgängen den Bestand neu
prüfen, bevor du einen weiteren Löschversuch startest. Verwaiste Verzeichnisse
werden getrennt aufgeführt und erfordern eine eigene Auswahl und Bestätigung.
Unbekannte Verzeichnisse, fremde Dateien und Symlinks werden nicht zum
Löschen freigegeben.

`delete <CMS-Device>` allein löscht die FHEM-Definition, nicht die
CMS-Dateien. Die vollständige Entfernung braucht beide Schritte; siehe
[Dateien und Befehle](Dateien-und-Befehle).

[Sicherungen und Umstellung](Sicherungen-und-Umstellung) ·
[Voraussetzungen und Sicherheit](Voraussetzungen-und-Sicherheit)
