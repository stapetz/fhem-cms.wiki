# Systemstatus und Live-Eventmonitor

## FHEM- und Systemstatus

![Systemstatus-Widget](images/handbuch/widget-system-monitor.png)
![Systemstatus-Widget konfigurieren](images/handbuch/config-system-monitor.png)

![Netzwerkkarte und Systemstatus in der Demo](images/handbuch/netzwerk-system.png)

Das Widget zeigt den Status einer FHEM-Abfrage, ausgewählte Systemwerte und
Informationen zu vorhandenen Log-Devices. Systemkennzahlen kommen aus einem
zugänglichen SYSMON-Device; wähle es in der Widgetkonfiguration bewusst als
Quelle aus.

![Systemstatus konfigurieren](images/handbuch/systemstatus-konfiguration.png)

### Quelle und Werte einrichten

1. Öffne **Einfügen → Widget hinzufügen → FHEM- und Systemstatus**.
2. Wähle ein vorhandenes SYSMON-Device als Systemquelle.
3. Prüfe die gefundenen Werteboxen und wähle, welche auf der Kachel sichtbar
   sein sollen.
4. Bei Bedarf ordne einer Box ein anderes verfügbares Reading, eine
   Bezeichnung oder eine Einheit zu.
5. Füge bei Bedarf eigene Werteboxen oder zusätzliche Verlaufskurven hinzu.
6. Speichere und kontrolliere das Ergebnis in der Homepage.

Das Widget richtet weder SYSMON noch Readings oder Protokollierung ein. Ohne
eine passende Quelle bleiben Systemwerte nicht verfügbar. Fehlende Werte
werden nicht als Null dargestellt. Einheiten werden angezeigt, aber nicht
umgerechnet.

Die Detailansicht zeigt verfügbare Statusinformationen zu FHEM, DbLog und
FileLog. Der Abrufstatus allein bestätigt nicht, dass alle Readings aktuell
sind oder eine Datenbank fehlerfrei arbeitet. Prüfe angezeigte Zeitpunkte
und Hinweise direkt in FHEM.

![Systemstatus-Detailansicht](images/handbuch/systemstatus-detail.png)

Verlaufsgraphen erscheinen nur für numerische Readings, die im Logcache
vorhanden sind. Das Widget stößt keinen vollständigen Datenbankscan an.

## Live-Eventmonitor

Öffne im Bearbeitungsmodus **Ansicht → Eventmonitor**. Der Monitor zeigt
eingehende FHEM-Ereignisse mit Zeit, Device, Reading und Wert.

![Live-Eventmonitor](images/handbuch/eventmonitor.png)

- Suche mit dem Textfilter nach Device, Reading oder Wert.
- **Anzeige pausieren** friert die sichtbare Liste ein; neue Ereignisse
  werden währenddessen weiter gepuffert.
- **Puffer leeren** entfernt die aktuell angezeigten Einträge.
- Mit **In eigenem Fenster öffnen** kannst du den Monitor separat verwenden.
- **X** oder **Escape** schließt Popup beziehungsweise Fenster.

Der Monitor empfängt Ereignisse über eine eigene WebSocket-Verbindung. Ohne
WebSocket zeigt er den Verbindungsstatus, kann Ereignisse aber nicht durch
Polling ersetzen. Es werden keine FHEM-Befehle gesendet. Zugriff und
sichtbare Geräte richten sich nach der FHEMWEB-Sitzung.

[Graphen](Graphen) · [Voraussetzungen und Sicherheit](Voraussetzungen-und-Sicherheit)
