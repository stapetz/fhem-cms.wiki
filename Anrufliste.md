# Anrufliste

Das Widget zeigt Anrufe eines FHEM-Devices vom Typ `FB_CALLLIST` an.

![Anruflisten-Widget mit Beispieldaten](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/widget-anrufliste-1.8.0.png)

*Widgetdarstellung mit ausschließlich erfundenen Anrufdaten.*

## Voraussetzungen

- Am Device `create-readings` auf `1` setzen.
- `visible-columns` muss die benötigten Felder enthalten.
- `number-of-calls` begrenzt die vom Device bereitgestellten Einträge.

Das Widget ändert keine Device-Attribute und erzeugt keine Readings. Fehlende
Readings und Spalten werden kenntlich gemacht; eine leere Liste wird von
fehlenden Readings unterschieden.

## Einrichten

1. Im Editor **Bearbeiten → Widget hinzufügen → Anrufliste** auswählen.
2. Gibt es genau ein passendes Device, ist es vorausgewählt. Bei mehreren das
   gewünschte über das Feld oder **Wählen …** auswählen.
3. Anzahl und sichtbare Spalten einstellen und speichern. Standardmäßig
   erscheinen fünf Anrufe mit Status, Name oder Nummer, Datum/Uhrzeit und Dauer;
   wählbar sind 1 bis 20. Das Device bestimmt die Reihenfolge.
4. Die anfängliche Höhe richtet sich nach der gewählten Anzahl. Spätere
   Änderungen der Anzahl verändern die Größe nicht automatisch; bei Bedarf
   im Rastereditor anpassen.

Unbekannte Status erscheinen neutral. Ein fehlgeschlagener ausgehender Anruf
ist anhand dieser Readings nicht zuverlässig als „besetzt“ unterscheidbar.
Anrufdaten sind persönlich: Zugriff auf CMS und FHEMWEB entsprechend schützen.

[Widgetübersicht](Widgets) · [Voraussetzungen und Sicherheit](Voraussetzungen-und-Sicherheit)
