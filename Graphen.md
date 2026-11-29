# Graphen und historische Werte

Historische Diagramme benötigen Werte, die FHEM bereits in DbLog oder FileLog
aufzeichnet. Wähle in der Konfiguration eine verfügbare Quelle und ein
geloggtes numerisches Reading. Das CMS liest die Historie; es richtet keine
Logging-Regeln ein.

## Diagramm: ein Reading

![Diagramm-Widget](images/handbuch/widget-fhem-chart.png)
![Diagramm konfigurieren](images/handbuch/config-fhem-chart.png)

Füge **Diagramm** hinzu, wähle Gerät und Reading und ergänze Titel und Einheit,
falls sinnvoll. Das Widget eignet sich für den Verlauf eines einzelnen
Messwerts. In der Live-Ansicht kann der Zeitraum angepasst werden. Bei
fehlenden Daten oder einer nicht erreichbaren Quelle erscheint eine Meldung.

## Graph: mehrere Datenreihen

![Graph-Widget](images/handbuch/widget-fhem-graph.png)
![Graph konfigurieren](images/handbuch/config-fhem-graph.png)

Füge **Graph** hinzu und gehe für jede Datenreihe so vor:

1. Gerät und geloggtes Reading auswählen.
2. Eine Datenquelle wählen oder die automatische Auswahl verwenden.
3. Einen Legendentext und eine gut unterscheidbare Farbe festlegen.
4. Bei Bedarf weitere Reihen hinzufügen.

Wähle den Diagrammtyp passend zum Vergleich: Linien für zeitliche Verläufe,
gestapelte Flächen für zusammengehörige Reihen oder eine Torte zum Vergleichen
der Werte im gewählten Zeitraum. In der Konfiguration kannst du Zeitraum, Auflösung und
Darstellung anpassen. Im Diagramm lassen sich einzelne Reihen über die
Legende ein- und ausblenden; Werte sind per Maus oder Touch ablesbar.

![Graph-Konfiguration](images/handbuch/graph-konfiguration.png)

![Graph in der Detailansicht](images/handbuch/graph-detail.png)

## Datenquellen und Zeitraum

Verwende für eine Reihe die Quelle, in der dein Reading protokolliert ist.
Bei automatischer Auswahl bevorzugt das CMS die verfügbare Quelle. Falls
mehrere Quellen passen, kontrolliere, ob die angezeigte Historie zum
gewünschten Gerät gehört.

Du kannst einen festen Zeitraum oder einen frei gewählten Bereich verwenden.
Wochen, Monate und Jahre orientieren sich an Kalenderzeiträumen. Eine
Auswahl oder Auflösung im Graphen ändert die dargestellte Zeitspanne, nicht
die gespeicherten Messwerte.

## Werte richtig vergleichen

Graphen rechnen Werte weder in gemeinsame Einheiten um noch integrieren sie
Leistung über die Zeit. Eine Summe mehrerer Leistungsmessungen ist daher
keine verbrauchte Energie; unterschiedliche Einheiten sind nicht direkt
vergleichbar. Prüfe Reading, Einheit und Zeitstempel jeder Reihe.

## Wenn keine Kurve erscheint

- Prüfe, ob das Reading in FHEM einen numerischen Wert liefert.
- Kontrolliere, ob DbLog oder FileLog es tatsächlich protokolliert.
- Wähle einen Zeitraum, in dem Messpunkte vorhanden sind.
- Prüfe die FHEM-Berechtigungen für die Logquelle und lade die Auswahl erneut.

[Systemstatus und Verlaufswerte](Systemstatus-und-Eventmonitor) ·
[Historische Daten](Historische-Daten) · [Alle Widgets](Widgets)
