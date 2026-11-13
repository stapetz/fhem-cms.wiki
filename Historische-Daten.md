# Historische Daten: DbLog und FileLog

Das Diagrammwidget zeichnet nicht selbst auf. Es liest Werte, die FHEM bereits
in **DbLog** oder **FileLog** gespeichert hat.

## Voraussetzungen

- Das gewünschte Reading ist numerisch.
- Es wird tatsächlich aufgezeichnet.
- Die Aufzeichnung umfasst den gewünschten Zeitraum.
- Bei FileLog deckt dessen Regexp das Reading ab.
- FHEM kann die konfigurierte Quelle lesen.

Wenn das Reading im Diagrammdialog fehlt, zuerst die Aufzeichnung prüfen,
nicht die Darstellung des Widgets.

## Automatische Quellenauswahl

Automatisch wird eine passende Quelle verwendet; DbLog hat Vorrang vor FileLog.
Bei mehreren Logdevices ist eine explizite Zuordnung am CMS-Device sinnvoll.

## Attribute am CMS-Device

| Attribut | Wirkung |
|---|---|
| `historySource auto` | Automatische Quellenauswahl. |
| `historySource dblog` | DbLog bevorzugt vorgeben. |
| `historySource filelog` | FileLog bevorzugt vorgeben. |
| `dbLog` | Name des zu verwendenden DbLog-Devices. |
| `fileLog` | Name des zu verwendenden FileLog-Devices. |

Beispiel mit **anzupassenden** Device-Namen:

```text
attr CMS historySource dblog
attr CMS dbLog MeinDbLog
```

Oder:

```text
attr CMS historySource filelog
attr CMS fileLog MeinFileLog
```

Die Logdevices müssen bereits korrekt eingerichtet sein.
Diese Befehle legen keine Datenbank oder Logdatei an.

## Diagramm einrichten

1. Diagrammwidget hinzufügen.
2. Device auswählen.
3. Geloggtes Reading auswählen.
4. Quelle, Zeitraum und Granularität festlegen.
5. Einheit kontrollieren und speichern.

Zeiträume: 24 Stunden, 7, 30 oder 365 Tage.
Granularitäten: automatisch, Rohdaten, 15 Minuten, 1 Stunde, 1 Tag.

## Aggregation verstehen

Höchstens 400 Punkte werden dargestellt.
Lange Zeiträume werden zusammengefasst: Mittelwert als Verlauf, Minimum und
Maximum als Band. Das ist keine zusätzliche Messung und verändert nicht die
ursprüngliche Aufzeichnung.

Die Anzeige wird alle fünf Minuten aktualisiert; Abfrageergebnisse werden
30 Sekunden zwischengespeichert.

## Leistung und Zuverlässigkeit

**Seit 1.10.0 fragt das CMS DbLog- und FileLog-Verläufe in separaten
Hintergrundprozessen ab.** Auch die Erkennung protokollierter Readings läuft
im Hintergrund. FHEMs Hauptschleife wartet nicht auf die Datenbankabfrage;
Gerätebedienung und Automatisierungen können währenddessen weiterlaufen.

- Das Diagramm zeigt während der Abfrage einen Ladezustand.
- Identische laufende Anfragen werden zusammengefasst; Ergebnisse werden
  30 Sekunden zwischengespeichert.
- Höchstens vier Worker arbeiten gleichzeitig; insgesamt sind bis zu
  32 laufende oder wartende Aufträge vorgesehen.
- Ein Worker hat ein Zeitlimit von 20 Sekunden. Fehler und Zeitüberschreitungen
  werden angezeigt, nicht als leere erfolgreiche Messreihe ausgegeben.
- Ist die Hintergrundverarbeitung nicht verfügbar, meldet das CMS einen Fehler;
  es wechselt nicht auf eine blockierende Abfrage in FHEMs Hauptprozess.

Die Auslagerung verhindert das Warten der Hauptschleife auf die Abfrage,
beseitigt aber nicht die CPU-, Datenbank- und Datenträgerlast. Bei großen Datenbanken:

- Zunächst kurze Zeiträume wählen.
- Grobe Granularität verwenden.
- Nicht unnötig viele Jahresdiagramme gleichzeitig öffnen.
- Datenbank und Abfragezeiten auf deiner Installation beobachten.

Eine Diagrammvergrößerung ersetzt keine effizientere Datenquelle.

## Diagnose

Zur lesenden Prüfung stehen folgende Befehle zur Verfügung:

```text
get CMS logreadings MeinSensor auto
get CMS history MeinSensor temperature 24h auto auto
```

`CMS`, `MeinSensor` und `temperature` durch die tatsächlichen Namen ersetzen.
Die Antwort ist technisch und kann Messwerte enthalten; nicht ungeprüft
öffentlich posten.
Während ein Hintergrundauftrag läuft, kann die Antwort
`{"status":"pending"}` lauten. Die CMS-Oberfläche fragt das Ergebnis nach;
bei einer manuellen Diagnose den lesenden Befehl später erneut ausführen.

[Diagrammwidget](Tabelle-Diagramm-und-SolarFlow) · [Fehlerhilfe](Fehlerhilfe-und-FAQ)
