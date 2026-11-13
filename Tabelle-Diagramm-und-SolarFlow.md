# Tabelle, Diagramm und SolarFlow

## Tabelle

![Screenshot des Tabellenwidgets mit Energiebeispielen](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/widget-tabelle.png)

*Echte Widgetdarstellung mit fiktiven Readingwerten und Summenzeile.*

### Einstellungsdialog: Tabelle

![Einstellungsdialog des Tabellenwidgets](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/dialog-tabelle.png)

*Der Dialog zeigt für die Übersicht eine Readingzeile. Weitere Zeilen legst du
mit „Reading hinzufügen“ an; die Widgetaufnahme darüber zeigt drei Zeilen.*

Die Tabelle fasst mehrere Readings zusammen, etwa Energiezähler oder
Temperaturen verschiedener Räume.

### Einrichten

1. **Tabelle** hinzufügen.
2. Wählen, ob alle Werte aus einem Device oder aus mehreren Devices stammen.
3. Bei einem Device dieses einmal auswählen; anschließend je Zeile das Reading.
4. Bei mehreren Devices je Zeile Device und Reading zuordnen.
5. Einheiten und bei Bedarf eigene Bezeichner ergänzen.
6. Überschriften und optionale Summe konfigurieren.

Beim Umschalten zwischen den Gerätemodi bleiben die vorhandenen Zeilen erhalten.
Als Zeilenname dient normalerweise der Alias, sonst der Device-Name.
Ein eigener **Bezeichner** überschreibt diese sichtbare Benennung.

### Überschriften und Summe

- Tabellenüberschrift ganz ausblendbar.
- Bezeichnungs- und Wertespaltenüberschrift anpassbar.
- Wertespaltenüberschrift einzeln ausblendbar.
- Optional Summe numerischer Einzelwerte unter der Tabelle.
- Summenbeschriftung standardmäßig „Summe“, änderbar oder ausblendbar.
- Summeneinheit explizit setzen oder automatisch übernehmen, wenn alle
  summierten Werte dieselbe Einheit haben.

**Nur fachlich zusammengehörige Werte summieren.** Gleiche Einheiten bedeuten
nicht automatisch, dass beispielsweise Zählerstände addiert werden sollten.
Einheitenbeschriftungen führen keine Umrechnung aus.

## Diagramm

![Screenshot des Diagrammwidgets mit Temperaturverlauf](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/widget-diagramm.png)

*Synthetische Messreihe im echten Diagrammwidget, einschließlich Min-/Max-Band.*

### Einstellungsdialog: Diagramm

![Einstellungsdialog des Diagrammwidgets](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/dialog-diagramm.png)

Ein Liniendiagramm zeigt den Verlauf eines **geloggten numerischen Readings**.
Aktuelle Readings allein erzeugen keine rückwirkende Historie.

Einstellbar sind:

| Einstellung | Möglichkeiten |
|---|---|
| Zeitraum | 24 Stunden, 7 Tage, 30 Tage, 365 Tage |
| Granularität | Automatisch, Rohdaten, 15 Minuten, 1 Stunde, 1 Tag |
| Datenquelle | Automatisch, DbLog, FileLog |
| Einheit | Freie Beschriftung mit Vorschlägen |

Nach Deviceauswahl werden tatsächlich geloggte Readings angeboten.
Die Darstellung enthält ein Min-/Max-Band sowie letzten, kleinsten und
größten Wert. Besucher können Zeitraum und Granularität vorübergehend umschalten.
Die Aktualisierung erfolgt alle fünf Minuten.

Es werden höchstens **400 Punkte** dargestellt; größere Datenmengen werden
zu Mittelwert, Minimum und Maximum zusammengefasst. Abfrageergebnisse sind
30 Sekunden zwischengespeichert.

Seit 1.10.0 laufen DbLog-/FileLog-Abfragen und die Reading-Erkennung in
Hintergrundprozessen statt in FHEMs Hauptschleife. Das Diagramm zeigt einen
Ladezustand; Fehler und Zeitüberschreitungen bleiben sichtbar. Die Datenbank
und der Datenträger werden dadurch weiterhin belastet, aber FHEM wartet
nicht synchron auf den Verlauf.

Einrichtung und Leistungsgrenzen: [Historische Daten](Historische-Daten).

## SolarFlow

![Screenshot des SolarFlow-Widgets](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/widget-solarflow.png)

*Fiktives Beispiel: PV 2400 W, Haus 900 W, Einspeisung 500 W und Batterieladung 1000 W.*

### Einstellungsdialog: SolarFlow

![Einstellungsdialog des SolarFlow-Widgets](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/dialog-solarflow.png)

SolarFlow stellt Leistungen zwischen PV, Haus, Netz und Batterie sowie einen
optionalen Batterieladestand dar.

### Quellen zuordnen

- **Ein Device:** einmal auswählen, dann die Readings zuordnen.
- **Mehrere Devices:** für jede Station Device und Reading wählen,
  höchstens fünf Devices.
- Nur die **PV-Leistung ist Pflicht**.
- Fehlt das Hausverbrauchsreading, wird der Hausverbrauch berechnet.
- Ohne Netz-/Batteriereading entfällt die jeweilige Station.

Für mit Magic vorgeschlagene SolaxModbus-Geräte bleibt diese Berechnung
zunächst ausgeschaltet, wenn sich der Hausverbrauch nicht eindeutig zuordnen
lässt. Sie kann in der Widget-Konfiguration bewusst aktiviert werden.

### Vorzeichen und Einheiten

Die ausgewählten Readings müssen zur erwarteten Vorzeichenkonvention passen:

- **Negativ:** Netzbezug bzw. Batterie entlädt, roter Ring.
- **Positiv:** Einspeisung bzw. Batterie lädt, grüner Ring.

Das CMS übernimmt die Werte der Geräte; es kennt nicht automatisch jede
Herstellerkonvention. Prüfe Netzbezug und Batterieladung an einem bekannten
Betriebszustand. Gegebenenfalls bereits in FHEM ein passendes Reading bereitstellen.

Die W-/kW-Auswahl steuert die Behandlung der Leistungsreadings.
Nicht mit dem freien Einheitenfeld eines Wertwidgets verwechseln.
Eine Leistung in W ist außerdem keine Energiemenge in kWh.

### Animation und Platzbedarf

Verbindungen bleiben grau und gleich dick. Bewegte Punkte visualisieren
Richtung und Stärke; unterhalb des Schwellwerts stehen sie still.
Bei aktivierter Systemeinstellung **Bewegung reduzieren** gibt es keine Bewegung.

Der Titel behält seinen eigenen Bereich oberhalb des Diagramms.
Ist er ausgeblendet, steht mehr Diagrammfläche zur Verfügung.
Das Widget liest Daten und schaltet keine Geräte.

[Widgetübersicht](Widgets) · [Beispielprojekt](Beispielprojekt)
