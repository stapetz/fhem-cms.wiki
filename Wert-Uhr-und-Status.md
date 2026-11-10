# Wert, Uhr und Status-Symbol

## Wert: ein Reading im Mittelpunkt

![Screenshot des Wertwidgets mit Temperaturanzeige](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/widget-wert.png)

*Echtes Widget aus Version 1.6.1 mit fiktiven Beispieldaten im dunklen Theme.*

### Einstellungsdialog: Wert

![Einstellungsdialog des Wertwidgets](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/dialog-wert.png)

1. **Wert** hinzufügen.
2. Device auswählen.
3. Reading aus der Liste auswählen.
4. Optional Titel, Einheit und Icon einstellen.
5. Speichern und Größe im Seitenraster anpassen.

Das Widget zeigt den aktuellen Wert groß an; ein Icon steht davor und die
Einheit dahinter. Bei fehlendem Wert erscheint ein Gedankenstrich.
Es liest nur und sendet keine Gerätebefehle.

### Beispiel

| Feld | Beispiel |
|---|---|
| Titel | Außentemperatur |
| Device | Ein vorhandener Außensensor |
| Reading | Dessen Temperaturreading |
| Einheit | `°C` |

Die tatsächlichen Namen aus deiner FHEM-Installation auswählen.
Für Gesamtenergie die Einheit des zugrunde liegenden Readings prüfen:
`kWh` als Text ist keine automatische Wh-/kWh-Umrechnung.

## Uhr / Datum

![Screenshot des Uhrwidgets mit Datum](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/widget-uhr.png)

*Beispiel der digitalen Uhr mit Datum; weitere Darstellungsvarianten sind einstellbar.*

### Einstellungsdialog: Uhr

![Einstellungsdialog des Uhrwidgets](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/dialog-uhr.png)

Als digitale Uhr, digitale Uhr mit Datum oder Analoguhr darstellbar.
Sekunden, Datum und Wochentag lassen sich ergänzend einblenden.

Die Anzeige nutzt die **lokale Zeit des Browsers**, nicht ein beliebiges
FHEM-Zeitreading. Bei falscher Zeit daher Uhrzeit und Zeitzone des
Anzeigegeräts kontrollieren.

## Status-Symbol

![Screenshot des Statuswidgets mit Fenstersymbol](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/widget-status.png)

*Echtes Statuswidget mit einem neutralen Beispielicon für ein geschlossenes Fenster.*

### Einstellungsdialog: Status-Symbol

![Einstellungsdialog des Statuswidgets](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/dialog-status.png)

Ein Reading wird anhand von Zuordnungen in ein Symbol mit Farbe übersetzt.

Beispiel für einen Fensterkontakt:

| Tatsächlicher Readingwert | Gewünschte Bedeutung |
|---|---|
| `open` | Fenster offen, auffällige Farbe |
| `closed` | Fenster geschlossen, ruhige Farbe |
| andere Werte | Nicht zugeordnete Werte erscheinen als Text |

Die Zuordnungen müssen den **exakten** Werten des Geräts entsprechen.
Ein Sensor kann statt `open` etwa andere Begriffe oder Zahlen liefern.

Das Status-Symbol ist eine Anzeige und löst keine Schaltaktion aus.

## Gestaltungstipps

- Status nicht ausschließlich über Farbe erklären; passende Icons/Titel nutzen.
- Den längsten erwartbaren Wert ausprobieren.
- Ähnliche Anzeigen auf einer Seite gleich groß gestalten.
- Einheiten nicht zusätzlich im Readingtext und im Einheitenfeld doppeln.

[Zur Widgetübersicht](Widgets) · [Steuerungswidgets](Thermostat-und-Steuerung)
