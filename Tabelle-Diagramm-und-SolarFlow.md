# Tabelle und Solarenergie

## Tabelle

![Tabellen-Widget](images/handbuch/widget-fhem-table.png)
![Tabelle konfigurieren](images/handbuch/config-fhem-table.png)

1. Füge **Tabelle** hinzu und wähle ein oder mehrere Geräte.
2. Ergänze für jede Zeile ein Reading.
3. Trage bei Bedarf eine eigene Beschriftung und Einheit ein.
4. Ordne die Zeilen so, dass zusammengehörige Werte leicht vergleichbar sind.

Ohne eigene Bezeichnung verwendet die Tabelle einen passenden Namen aus der
ausgewählten Quelle. Einheiten beschriften Werte, aber führen keine
Umrechnung durch.

## SolarFlow

![SolarFlow-Widget](images/handbuch/widget-fhem-solarflow.png)
![SolarFlow konfigurieren](images/handbuch/config-fhem-solarflow.png)

Wähle die Readings deines Energiesystems für PV-Leistung, Hausverbrauch,
Netzleistung, Batterie und Ladezustand. Ordne nur Werte zu, die tatsächlich
vorhanden sind, und prüfe die Vorzeichen und Bedeutungen der Leistungswerte
anhand der Geräte- oder FHEM-Dokumentation. Leistung und Energie sind
unterschiedliche Größen; wähle die passenden Readings und Einheiten.

Fehlende Komponenten kannst du in der Widgetkonfiguration unberücksichtigt
lassen. Das Widget berechnet keine unbekannten Werte und erzeugt keine
Messwerte.

## Solar und Energiefluss

![Solar- und Energiefluss-Widget](images/handbuch/widget-fhem-solar-energy.png)
![Solar und Energiefluss konfigurieren](images/handbuch/config-fhem-solar-energy.png)

Dieses Widget kombiniert den aktuellen Energiefluss mit Ertragswerten
mehrerer Anlagen. Wähle die bereitgestellten Readings für PV, Haus, Netz,
Batterie und Ladezustand sowie die Zeiträume für Erträge. Füge für jede
Anlage einen aussagekräftigen Namen hinzu und ordne ihre Stunden-, Tages-,
Monats-, Jahres- oder Gesamtwerte den passenden Feldern zu.

Prüfe, ob Werte Leistung oder aufsummierte Energie darstellen. Das Widget
wandelt Einheiten nicht automatisch um und leitet Verbrauchswerte nicht aus
unbekannten Größen ab.

[Graphen und historische Werte](Graphen) · [Alle Widgets](Widgets)
