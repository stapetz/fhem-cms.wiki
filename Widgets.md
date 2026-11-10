# Widgetübersicht

Widgets über **Bearbeiten → Widget hinzufügen** einfügen. Die Suche erleichtert
die Auswahl. Einstellungen später über den Stift am Widget öffnen.

Auf den verlinkten Beschreibungsseiten findest du zu **jedem der 13 Widgettypen
einen Screenshot**. Die Aufnahmen zeigen die echten Komponenten aus Version
1.6.1 mit neutralen Beispieldaten, keine privaten Geräte. Größe, Theme,
Titelanzeige und weitere Einstellungen können deine Darstellung verändern.

| Widget | Aufgabe | Geräte bedienen? | Anleitung |
|---|---|---|---|
| Wert | Ein einzelnes Reading groß anzeigen. | Nein | [Wert](Wert-Uhr-und-Status) |
| Uhr / Datum | Browserzeit digital oder analog darstellen. | Nein | [Uhr](Wert-Uhr-und-Status) |
| Status-Symbol | Readingwerte in Icons/Farben übersetzen. | Nein | [Status](Wert-Uhr-und-Status) |
| Thermostat | Ist-/Solltemperatur und weitere Heizungsinformationen. | Ja, soweit angeboten | [Thermostat](Thermostat-und-Steuerung) |
| Schalter | Zwischen An und Aus schalten. | Ja | [Schalter](Thermostat-und-Steuerung) |
| Taster | Einen Befehl ohne Parameter auslösen. | Ja | [Taster](Thermostat-und-Steuerung) |
| Schieberegler | Einen vom Device angebotenen Slider bedienen. | Ja | [Regler](Thermostat-und-Steuerung) |
| Tabelle | Mehrere Readings mit optionaler Summe anzeigen. | Nein | [Tabelle](Tabelle-Diagramm-und-SolarFlow) |
| Diagramm | Geloggte numerische Messwerte darstellen. | Nein | [Diagramm](Tabelle-Diagramm-und-SolarFlow) |
| SolarFlow | Leistungen zwischen PV, Haus, Netz und Batterie zeigen. | Nein | [SolarFlow](Tabelle-Diagramm-und-SolarFlow) |
| Text | Formatierten Inhalt, Bilder und Live-Platzhalter kombinieren. | Nein | [Text](Text-und-Bilder) |
| Freies HTML | Bereinigtes HTML mit Live-Werten darstellen. | Keine freien Skripte | [HTML](Platzhalter-und-HTML) |
| LinkWidget | Interne/externe Ziele oder Dokumente als Kacheln anbieten. | Navigation/Download | [LinkWidget](LinkWidget) |

## Gemeinsame Einstellungen

- **Titel** benennt das Widget auch in Verwaltungsdialogen.
- **Titel anzeigen** steuert die sichtbare Titelzeile.
- Die Titelausrichtung kommt aus den globalen Seiteneinstellungen.
- Position und Größe direkt im Seitenraster ändern.
- **Widget löschen** entfernt das Widget aus dem Entwurf; nicht automatisch
  seine im Assetmanager gespeicherten Dateien.

## Device und Reading auswählen

Technischen Device-Namen und Reading-Namen nicht mit sichtbaren Titeln
verwechseln. Die Suchdialoge helfen unter anderem mit Name, Alias, Typ und Raum.
Ein vorhandener Alias kann zusätzlich unter dem ausgewählten Device erscheinen.

Nach einem Gerätewechsel die angebotenen Readings und Set-Befehle erneut prüfen.
Die Namen und Möglichkeiten sind nicht für alle Gerätetypen gleich.

## Einheiten

Wert, Tabelle, Diagramm und Platzhalter verwenden ein freies Einheitenfeld mit
Vorschlagsbuttons. Ein leeres Feld bedeutet keine Einheit; eigene Einheiten sind
möglich, bei den gemeinsamen Einheitenfeldern bis 16 Zeichen.

**Eine Beschriftung rechnet den Wert nicht um.** Ein Reading mit Wh wird durch
die Auswahl von `kWh` nicht automatisch durch 1000 geteilt.
SolarFlows W-/kW-Einstellung ist ein gesonderter fachlicher Umrechnungsfall.

## Live-Daten und Verbindungsfehler

Bei Verbindungsproblemen können letzte Werte mit „Veraltet seit …“ erscheinen.
Ein alter sichtbarer Wert ist kein Nachweis einer aktuellen Geräteverbindung.
Nach Wiederherstellung wird erneut gelesen; siehe [Fehlerhilfe](Fehlerhilfe-und-FAQ).
