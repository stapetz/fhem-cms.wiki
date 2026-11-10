# Sicherungen, Wiederherstellung und Umstellung

## Was muss gesichert werden?

Eine vollständige Sicherung umfasst zusammengehörig:

- FHEM-Konfiguration,
- CMS-Konfigurationen, Entwurf und Backups,
- Bilder und Dokumente,
- Modul und zugehörige Frontenddateien.

Eine reine Konfigurationssicherung enthält **keine Medien**.
Auch die Wiederherstellung eines älteren Seitenbackups holt eine inzwischen
gelöschte Assetdatei nicht zurück.

Die Pfade stehen unter [Dateien und Befehle](Dateien-und-Befehle).
Für konsistente externe Sicherungen Schreibzugriffe vermeiden bzw. die
FHEM-Instanz passend zu Ihrem Sicherungsverfahren anhalten.

## Automatische Konfigurationsbackups

Beim Veröffentlichen wird der bisherige Live-Stand gesichert.
Diese Sicherungen schützen Konfigurationen, ersetzen aber kein vollständiges
Backup und keine Prüfung auf Wiederherstellbarkeit.

## Wiederherstellung im aktuellen Editor

1. **Datei → Sicherungen / Wiederherstellung** öffnen.
2. Gewünschtes Backup auswählen.
3. **Backup prüfen** wählen.
4. Live und Backup im Vergleich ansehen.
5. Die geforderte externe Sicherung prüfen/bestätigen.
6. **Backup wiederherstellen** ausführen.

Ein vorhandener Entwurf muss für diese Wiederherstellung vorher veröffentlicht
oder verworfen werden. Nicht unüberlegt veröffentlichen, nur um die Sperre zu lösen:
entscheiden Sie fachlich, welcher Stand erhalten bleiben soll.

**Eine ausgewählte Entwurfssicherung wird nicht automatisch als Entwurf
wiederhergestellt.** Der Restore ersetzt den Live-Stand.
Für einen vollständigen Rollback mit getrenntem Entwurf müssen beide
Originaldateien aus den zugehörigen Sicherungen bei gestopptem FHEM
wiederhergestellt werden.

## Alte Layouts auf Schema 5 umstellen

Neue CMS-Devices starten bereits in Schema 5.
Bei alten Devices zeigt der Editor **Jetzt umstellen**.

### Vorher

- Vollständige externe Sicherung anlegen.
- Alle beteiligten Browserfenster berücksichtigen.
- Wissen, dass Positionen und Größen neu vergeben werden.

### Ausführen

**Jetzt umstellen** direkt im Editor wählen.
Alternativ ist vorgesehen:

```text
set CMS layoutupgrade
```

Es gibt keine zusätzliche Rastervorschau, Sicherungscheckbox oder
Einzelbestätigung im Umstellungsablauf. Deshalb vorher selbst sichern.
Die separate Seite unter dem FHEMWEB-Pfad
`fhem-cms/examples/migration-preview.html` bietet ebenfalls den Umstellungsbutton.
Der historische Dateiname bedeutet nicht, dass die Aktion nur eine Vorschau ist.

### Ergebnis

- Alle Seiten werden auf Schema 5 mit 12 Spalten umgestellt.
- Widgets und Einstellungen sowie beide Platzhalterformen bleiben erhalten.
- Live und vorhandener Entwurf werden **getrennt** umgestellt.
- Der Entwurf wird nicht automatisch veröffentlicht oder verworfen.
- Die Navigation belegt die erste Rasterzeile.
- Widgets werden in bisheriger Reihenfolge mit drei Kacheln je Zeile neu angeordnet.
- Bilder/Dokumente werden nicht verändert.
- Danach Positionen und Größen im Editor nacharbeiten.

## Sicherungen und Journal bei der Umstellung

Das Modul prüft beide Konfigurationen und erstellt bytegenaue Sicherungen.
Die Dateinamen stehen im FHEM-Log bzw. auf der separaten Umstellungsseite.
Ein `layout-upgrade.json`-Journal hält einen begonnenen Auftrag fest.

Wird die Umstellung unterbrochen, bleiben Sicherungen erhalten. Zugriffe auf
einen gemischten Layoutstand werden gesperrt; beim Neustart wird der Auftrag
fortgesetzt. Extern veränderte oder ungültige Daten werden nicht blind überschrieben.

Bei Fehlern zuerst Log, Journal und Sicherungen prüfen.
Keine wiederholten direkten Dateischreibversuche starten.
Die automatischen Sicherungen sind keine Garantie gegen Stromausfall oder
gleichzeitige externe Schreiber.

## Rückkehr zu einer älteren Modulversion

Nicht lediglich eine ältere `.pm`-Datei installieren.
Ältere Module können Schema 5 nicht sicher interpretieren.
Für einen Versions-Rollback nur einen vollständigen, zusammengehörigen
Code-, Asset- und Datenstand verwenden und zunächst isoliert testen.

## Interne Befehle nicht als Anleitung verwenden

`version5draft`, `migrationcommit` und weitere zustandsgebundene
Transaktionsbefehle sind Schnittstellen der Oberfläche.
Die alten direkten `config`-/`draft`-Schreibwege sind für Schema 5 nicht
der unterstützte Bearbeitungsweg. Verwenden Sie die Dialoge.

[Updates](Updates-und-Versionen) · [Fehlerhilfe](Fehlerhilfe-und-FAQ)
