# fhem-cms – das Anwenderhandbuch

**Eigene Smart-Home-Oberflächen gestalten, ohne jede Seite von Hand zu programmieren.**

fhem-cms verbindet die Geräte und Readings von FHEM mit einem grafischen
Seiteneditor. Aus Anzeigen, Bedienelementen, Texten, Bildern und Links entsteht
eine persönliche Oberfläche für Rechner, Tablet und Smartphone.

Dieses Wiki beschreibt die **stabile Version 1.14.0** mit Raster und
pixelgenauem Freeform-Layout (Schema 6). Entwicklungsfunktionen sind
nicht automatisch Bestandteil der stabilen Version.

## Neu in 1.14.0: der interaktive Floorplan

- [Floorplan Küche – die vollständige Schritt-für-Schritt-Anleitung](Floorplan-Kueche)
  mit elf echten Screenshots: neue Seite, Grundriss aus dem Assetmanager,
  Temperatur, Thermostat und Schalter.
- Kompakte Pins ordnen Livewerte direkt einem Raum zu; die vollständigen
  Widgetkarten bleiben mit einem Tippen oder Halten erreichbar.
- Bildbezogene Prozentpositionen erhalten die Raumzuordnung beim Skalieren.
  Große Pin-Treffflächen und Bearbeitungswerkzeuge bleiben gut bedienbar.
- Einzelne Seiten dürfen das gemeinsame Hintergrundbild überschreiben.
  Normale Karten und andere Layouts bleiben parallel möglich.
- Einheitliches Schließen-X in Dialogen und Widgets, konfigurierte
  Pin-Icons ohne Ersatzsymbole und ausdrücklich auswählbare Pin-Readings.

## Neu in 1.13.0

- [Freies HTML](Platzhalter-und-HTML) mit 50.000 Unicode-Zeichen,
  erweiterten passiven SVG-/CSS-Möglichkeiten und präziser Quelltextdiagnose.
- [Zentrale Administration](Dateien-und-Befehle#zentrale-administration)
  für Bestand, Purge/Delete und JSON-Import/-Export je CMS.
- [Kioskseiten](Seiten-und-Navigation#kioskseiten-seit-1130) mit kopierbarer
  Live-URL; Navigationseinstellungen auf allen Seiten.
- Besser lesbare Standardwidgets, ruhige SolarFlow-Zahlen und grafische
  Anrufsymbole. Eigene Freehtml-Layouts werden nicht umgestaltet.
- [Cache-Revalidierung und sichtbarer Browserstand](Updates-und-Versionen).

## Neu in 1.12.0

- [Freeform und mobile Darstellung](Layout-und-mobile-Ansicht): Widgets frei
  platzieren, gemeinsame Seitengröße und ruhige Navigation beim Seitenwechsel.
- [DWD-Wetter](DWD-Wetter): Vorhersage, amtliche Warnungen und wählbare
  Temperaturquelle bis hin zum eigenen FHEM-Thermometer.
- Korrigierte analoge Uhr und Popup-Scrollschutz auch in Safari.
  Statt des Vorlagenmenüs steht weiterhin **Widget kopieren** zur Verfügung.

![CMS-Startseite mit Thermostaten, Linkkacheln und Verlauf](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/cms-start-1.9.0.png)

*Echte, für die Dokumentation freigegebene CMS-Ansicht vom 12.11.2026.
Die Aufnahme zeigt den zu 1.9.0 gehörenden Funktionsstand auf der Testinstanz.*

## Neu in 1.11.0

- [VolvoConnect-Fahrzeugwidget](VolvoConnect-Widget) mit Kompakt-/Vollansicht,
  Info- und Aktionspopup sowie verschiebbaren, skalierbaren Detailkarten.
  **Nur zusammen mit dem
  [VolvoConnect-Modul](https://github.com/stapetz/fhem-modules/tree/main/docs/volvo)**;
  die Widgetanleitung verlinkt Installation und Bedienung des Moduls.
- [Solar und Energiefluss](Tabelle-Diagramm-und-SolarFlow#solar-und-energiefluss)
  mit optionalen Ertragskarten; beide Solarwidgets auch für passende
  Leistungsmesser, ohne unbekannten Hausverbrauch zu erfinden.
- Einheitliches themegerechtes Widgetdesign, bessere Safari-/Mobilansicht
  und stabile Scrollposition bei Liveupdates.
- [Gerät zuerst hinzufügen](Widgets#gerät-zuerst-hinzufügen),
  [Wert auswählen](Thermostat-und-Steuerung#wert-auswählen), breite
  Konfigurationsdialoge und übersichtliche Tabelleneinheiten.
- [Freies HTML mit HTML/SVG/CSS-Positivliste und Live-Fahrzeugkarte](Platzhalter-und-HTML),
  neue Menüs, gemerkte Bearbeitungsraster und rasterfreie Vorschau.
- Einheitliches Escape-Verhalten und deutsche Datumsdarstellung.

## Ebenfalls enthalten: 1.10.0

Widget-/Seitenkopien, gruppierte Konfigurationsdialoge,
semantische Statusfarben, Hintergrundabfragen für Diagramme, verbesserter
Einrichtungsassistent und globale CMS-Administration.
[Details und Updatehinweise](Updates-und-Versionen).

## Neu in 1.9.0

- [Interne Seiten als Modal-Popup](LinkWidget) öffnen, ohne die Hauptseite zu verlassen.
- [Bilder zuschneiden und skalieren](Assetmanager), als Varianten neben dem Original.
- LinkWidget-Größe passend zum Inhalt; nötige Nachbarverschiebungen vorab
  ansehen und ausdrücklich bestätigen. Kachelbilder bereits im Editor sehen.
- [Gesamte Inhaltsbreite nutzen](Layout-und-mobile-Ansicht), mit verbessertem
  mobilen Umbruch und Navigation im Hoch-/Querformat.
- Escape schließt auch die fokussierte Geräte-Vorschau; `VERSION` bleibt bei
  fehlgeschlagener Initialisierung sichtbar.

## Neu: Theme-Manager

Mit **Forest Green, Hell, Liquid Glass, OLED Black und Catppuccin Mocha**
gestaltest du dein CMS unter **Bearbeiten → Seiteneinstellungen**. Bilder
können pro Seite oder gemeinsam verwendet werden; die Smartphone-Vorschau
zeigt Änderungen direkt. [Theme-Manager und Hintergrundbilder](Theme-Manager)
erklärt auch die Liquid-Glass-Regler und das Veröffentlichen.

## Neu hier?

1. [Idee und Funktionsumfang kennenlernen](Systemidee)
2. [Voraussetzungen und Zugriffsschutz prüfen](Voraussetzungen-und-Sicherheit)
3. [Installieren und das erste CMS-Device anlegen](Installation)
4. [In wenigen Schritten die erste Seite erstellen](Erste-Schritte)
5. [Entwurf, Vorschau und Veröffentlichen verstehen](Editor-und-Veroeffentlichen)

## Das Handbuch

| Bereich | Seiten |
|---|---|
| Einführung | [Systemidee](Systemidee), [Begriffe](Begriffe), [Voraussetzungen und Sicherheit](Voraussetzungen-und-Sicherheit) |
| Einrichtung | [Installation](Installation), [Updates und Versionen](Updates-und-Versionen), [Erste Schritte](Erste-Schritte) |
| Gestaltung | [Editor und Veröffentlichen](Editor-und-Veroeffentlichen), [Theme-Manager](Theme-Manager), [Seiten und Navigation](Seiten-und-Navigation), [Layout und mobile Ansicht](Layout-und-mobile-Ansicht) |
| Widgets | [Übersicht](Widgets), [VolvoConnect](VolvoConnect-Widget), [Anrufliste](Anrufliste), [Wert, Uhr und Status](Wert-Uhr-und-Status), [Thermostat und Steuerung](Thermostat-und-Steuerung), [Tabelle, Diagramm und SolarFlow](Tabelle-Diagramm-und-SolarFlow) |
| Inhalte | [Text und Bilder](Text-und-Bilder), [Platzhalter und freies HTML](Platzhalter-und-HTML), [LinkWidget](LinkWidget), [Assetmanager](Assetmanager) |
| Betrieb | [Historische Daten](Historische-Daten), [Sicherungen und Umstellung](Sicherungen-und-Umstellung), [Dateien und Befehle](Dateien-und-Befehle), [Fehlerhilfe und FAQ](Fehlerhilfe-und-FAQ) |
| Praxis | [Beispielprojekt](Beispielprojekt) |

## Drei wichtige Regeln

- **Seitenänderungen sind zunächst Entwürfe.** Die Homepage ändert sich erst
  durch Veröffentlichen.
- **Assetaktionen wirken sofort.** Hochladen, Umbenennen, Verschieben und
  Löschen werden nicht durch „Entwurf verwerfen“ rückgängig gemacht.
- **Der Bearbeitungsmodus ist kein Zugriffsschutz.** Anmeldung und Rechte
  müssen in FHEM/FHEMWEB eingerichtet werden.

## Projekt und Hilfe

- [Quellcode und README](https://github.com/stapetz/fhem-cms)
- [Veröffentlichte Versionen](https://github.com/stapetz/fhem-cms/releases)
- [Fehler oder Ideen melden](https://github.com/stapetz/fhem-cms/issues)
- [Anwenderdokumentation im Repository](https://github.com/stapetz/fhem-cms/blob/main/docs/ANWENDER.md)

Keine Zugangsdaten, privaten Adressen oder unbereinigten Konfigurationsdateien
in öffentliche Issues oder Wiki-Beispiele übernehmen.
