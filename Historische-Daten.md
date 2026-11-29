# Historische Daten für Widgets

Graphen zeigen nur Daten, die FHEM bereits in DbLog oder FileLog gespeichert
hat. Bevor du ein Diagramm konfigurierst, prüfe, ob die gewünschte Quelle das
Gerät und Reading protokolliert.

1. Öffne den Dialog für **Diagramm** oder **Graph**.
2. Wähle ein Gerät und eine verfügbare historische Quelle.
3. Wähle ein protokolliertes Reading.
4. Prüfe den Zeitraum und passe die Anzeige an.

Wenn ein Reading nicht angeboten wird, kontrolliere zuerst die Log-
Konfiguration in FHEM. Das CMS ändert keine Logging-Regeln und erzeugt keine
historischen Messpunkte.

## Verfügbarkeit in der Administration prüfen

Öffne in der Administration die Übersicht der historischen Logquellen. Sie
hilft zu erkennen, ob DbLog oder FileLog für die Auswahl verfügbar sind.

![Übersicht der historischen Logquellen](images/handbuch/log-cache.png)

Ist die erwartete Quelle oder das Reading nicht aufgeführt, prüfe dessen
Aufzeichnung in FHEM und lade die Übersicht nach der Korrektur neu.

Für die Darstellung einzelner und mehrerer Reihen siehe
[Graphen und historische Werte](Graphen).
