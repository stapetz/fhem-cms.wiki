# Anrufliste

Das Widget zeigt Anrufe eines FHEM-Devices vom Typ `FB_CALLLIST` an.

Seit 1.13.0 nutzt die native Liste größere responsive Texte und lokale
Grafiksymbole für eingehende, ausgehende und verpasste Anrufe.
Die kompakte Spaltenüberschrift **Art** trägt die zugängliche Bezeichnung
**Status**. Kleine Kacheln können weiterhin intern scrollen.
Eigene Telefonlisten im freien HTML sind nicht dieses native Widget und
werden durch dessen Gestaltung nicht verändert.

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

1. Im Editor **Einfügen → Widget hinzufügen → Anrufliste** auswählen.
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
