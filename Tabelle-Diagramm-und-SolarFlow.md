# Tabelle, Diagramm und SolarFlow

Seit 1.13.0 sind Standardwidget-Texte responsiv besser lesbar.
SolarFlow verwendet ruhigere, weniger fette Kreiswerte mit getrennten
Einheiten; die Solar-/Energieübersicht erhält eine ausgewogene
Hierarchie für Bezeichnungen und Leistungswerte.
Eigene Solardarstellungen im freien HTML werden nicht umgestaltet.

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
**Ab 1.11.0:** Ohne eigenen Bezeichner zählt die tatsächliche Quelle:
bei einem Device der Readingname, bei mehreren **Gerätename: Readingname**.
Der Dialog zeigt diese Vorgabe im leeren Feld; eigene Bezeichner bleiben
erhalten. Ein Gerätewechsel lädt die Readings frisch und belegt die Auswahl
neu vor. Einheit und Vorschläge stehen in einer eigenen Zeile über die Breite.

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
- Ohne Hausverbrauchsreading bleibt der Wert unbekannt; es wird kein
  Hausverbrauch erfunden. Eine alte Ableitungsoption ersetzt keinen Messwert.
- Ohne Netz-/Batteriereading entfällt die jeweilige Station.

Auch geeignete Leistungsmesser, etwa ein Messstecker am Balkonkraftwerk,
werden unter **Gerät hinzufügen** angeboten. Bei mehreren möglichen
Leistungsreadings muss die passende Quelle ausdrücklich gewählt werden.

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

## Solar und Energiefluss

Zusätzlicher Widgettyp neben SolarFlow mit verbundenen Stationen für
PV, Haus, Batterie und Netz sowie optionalen Tages-/Gesamtertragskarten.
Die Reading-Zuordnung und Einheiten werden im Standarddialog festgelegt;
passende Readings können vorgeschlagen werden. Nur PV-Leistung ist Pflicht.
Nicht zugeordnete Stationen und Ertragskarten entfallen; echte Nullwerte
bleiben sichtbar. Unbekannter Hausverbrauch wird nicht berechnet.

Auch hier sind ein Device oder mehrere Quellen möglich, einschließlich
geeigneter Leistungsmesser. Die Flusslinien enden an den Boxrändern.
Auf kleinen Displays passen sich Stationen und Inhaltshöhe an; Safari
und Home-Bildschirm-Ansicht verwenden dieselbe responsive Darstellung.

[Widgetübersicht](Widgets) · [Beispielprojekt](Beispielprojekt)
