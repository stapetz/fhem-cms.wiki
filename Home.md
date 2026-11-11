# fhem-cms – das Anwenderhandbuch

**Eigene Smart-Home-Oberflächen gestalten, ohne jede Seite von Hand zu programmieren.**

fhem-cms verbindet die Geräte und Readings von FHEM mit einem grafischen
Seiteneditor. Aus Anzeigen, Bedienelementen, Texten, Bildern und Links entsteht
eine persönliche Oberfläche für Rechner, Tablet und Smartphone.

Dieses Wiki beschreibt die **stabile Version 1.8.0** und den aktuellen
Schema-5-Editor. Entwicklungsfunktionen sind
nicht automatisch Bestandteil der stabilen Version.

![Schematische Beispieloberfläche](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/beispiel-dashboard.png)

*Die Grafik ist ein Gestaltungsbeispiel mit erfundenen Daten, kein Screenshot
einer produktiven Installation.*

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
| Widgets | [Übersicht](Widgets), [Anrufliste](Anrufliste), [Wert, Uhr und Status](Wert-Uhr-und-Status), [Thermostat und Steuerung](Thermostat-und-Steuerung), [Tabelle, Diagramm und SolarFlow](Tabelle-Diagramm-und-SolarFlow) |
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
