# Beispielprojekt: eine kleine Hausoberfläche

Das Beispiel beschreibt einen möglichen Aufbau mit **erfundenen Namen und
Messwerten**. Die genannten Sensoren/Aktoren werden dadurch nicht in FHEM angelegt.
Wählen Sie in Ihrer Installation passende vorhandene Devices.

## Zielbild

Drei Seiten:

| Seite | Inhalt |
|---|---|
| Start | Uhr, Außentemperatur, Fensterstatus und Links zu den Themen. |
| Wohnen | Raumtemperatur, Thermostat, Lichtschalter und kurzer Hinweistext. |
| Energie | PV-Leistung, SolarFlow, Energiezähler und historisches Diagramm. |

![Schematisches Dashboard mit Beispieldaten](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/beispiel-dashboard.png)

*Gestaltungsbeispiel, keine exakte Abbildung des Editors.*

## 1. Grundstruktur

1. [Installieren](Installation) und CMS-Device öffnen.
2. In [Navigation bearbeiten](Seiten-und-Navigation) die drei Seiten anlegen.
3. Verständliche Navigationsbeschriftungen vergeben.
4. Mit 12 oder 24 Rasterspalten beginnen.
5. Einheitliches Theme und Titelausrichtung festlegen.

## 2. Startseite

- Textwidget mit Begrüßung und einer kurzen Erklärung.
- Digitale Uhr mit Datum.
- Wertwidget für die Außentemperatur.
- Status-Symbol für ein Fenster.
- LinkWidget mit „Wohnen“ und „Energie“ als interne Ziele.

Für die Linkkacheln optionale neutrale Bilder im Assetmanager ablegen.
Linktexte zunächst sichtbar lassen.

## 3. Raumseite „Wohnen“

- Wertwidget für die Raumtemperatur.
- Thermostat mit Ist-/Sollwert und verfügbaren Betriebsarten.
- Schalter für eine ungefährliche Lampe.
- Textwidget mit einem Hinweis auf die Bedienung.

Vor dem ersten Schalten die tatsächlichen Befehle und FHEM-Rechte prüfen.
Keine Heizung oder andere kritische Aktoren allein aufgrund eines Beispiels
mit unbekannten Zuordnungen bedienen.

## 4. Energieseite

- Wertwidget für aktuelle PV-Leistung.
- SolarFlow mit passenden Leistungsreadings.
- Tabelle für fachlich zusammengehörige Energiezähler.
- Diagramm eines bereits geloggten numerischen Readings.

Leistung in W/kW und Energie in Wh/kWh unterscheiden.
Die Einheit im Wertwidget korrigiert keine falsche Skalierung.
Bei SolarFlow Netzbezug/Einspeisung und Laden/Entladen mit bekannten Zuständen testen.

## 5. Assetstruktur

Beispiel für eine überschaubare Ordnerstruktur:

```text
Stammordner
├── Bilder
│   ├── Raeume
│   └── Symbole
└── Dokumente
    └── Anleitungen
```

Im Assetmanager zunächst `Bilder` erstellen, hineingehen und dort die
Unterordner anlegen. Mehrfachupload direkt im gewünschten Zielordner starten.
Ein PDF kann beispielsweise über eine zusätzliche Dokumentkachel erreichbar sein.

## 6. Layout prüfen

- Kacheln grafisch anordnen und bei Bedarf automatisch verdichten.
- Auf Desktop gleiche verfügbare Breite in Editor und Vorschau vergleichen.
- Smartphone-Vorschau, Hoch-/Querformat und Burger-Menü prüfen.
- Lange Titel und große Werte ausprobieren.
- Alle internen Links und Dokumentdownloads testen.

## 7. Veröffentlichen

Erst wenn der Entwurf stimmt: **Datei → Entwurf veröffentlichen**.
Homepage neu laden und am tatsächlich verwendeten Tablet/Smartphone prüfen.

## 8. Sichern

Nicht nur das Layout sichern, sondern auch Bilder, Dokumente und FHEM-Konfiguration.
Eine Liste wichtiger Device-/Readingzuordnungen hilft bei späteren Änderungen.
Keine Zugangsdaten in eine öffentlich zugängliche Anleitung schreiben.

[Zur Startseite](Home) · [Erste Schritte](Erste-Schritte) · [Widgets](Widgets)
