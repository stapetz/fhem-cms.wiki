# fhem-cms – dein FHEM, übersichtlich gestaltet

**Gestalte eine klare Smart-Home-Oberfläche, ohne HTML-Kenntnisse zu brauchen.**

fhem-cms integriert sich direkt in eine bestehende FHEM-/FHEMWEB-Umgebung und
macht aus deinen FHEM-Geräten und ihren Live-Readings ein persönliches
Dashboard. Keine zusätzliche Datenbank, kein eigener Webserver und kein weiterer
Node-/Backend-Server sind erforderlich. Ordne Anzeigen und Bedienelemente per
Maus oder Touch an, ergänze Texte, Bilder und Links und prüfe jede Änderung,
bevor du sie veröffentlichst.

Dieses Handbuch beschreibt den stabilen Funktionsstand **1.57.4**.

## Neu: Container und Anzeigeinstrument

- [Container](Editor-und-Gruppen#widgets-in-containern) ordnen verschachtelte
  Widgets an und unterstützen direktes Ziehen zwischen Container und Seite.
- Das [Anzeigeinstrument](Wert-Uhr-und-Status#anzeigeinstrument) zeigt
  numerische Readings als Balken oder Halbkreis, ohne Geräte zu schalten.
- Device- und Readingfelder öffnen die Suche direkt; Widgets und Texteditor
  verwenden den nativen Farbwähler.

## Einrichtung und Bildgalerie

- [Einrichtungsassistent](Einrichtungsassistent): Magic oder geführte Auswahl
  mit echten Widgetvorschauen, Zielgerät, Theme und Layoutdichte.
- [Bild anzeigen / Slideshow](Bild-anzeigen-und-Slideshow): Einzelbilder,
  dynamische Ordner, unabhängige Bildfolgen und übersichtliche Bildauswahl.
- Beide Anleitungen enthalten mehrere Screenshots und einen animierten
  Rundgang mit **2,5 Sekunden je Ansicht**. Alle Beispiele sind neutral.
- Navigation direkt am Element skalieren; Assetrichtlinien je CMS in der
  globalen Administration verwalten; Energiequellen mit expliziten Einheiten
  und Flussrichtungen konfigurieren.

![Dashboard im CMS](images/handbuch/dashboard.png)

## Das kannst du gestalten

- **Live-Daten:** Werte, Zustände, Tabellen, Wetter und Energie aus deinen
  FHEM-Geräten – ohne Daten erneut in einer zweiten Oberfläche einzutragen.
- **Bedienung:** Thermostate, Schalter, Taster, Regler und Auswahllisten, die
  die für dein Gerät verfügbaren FHEM-Befehle verwenden.
- **Inhalte:** Überschriften, formatierte Texte, Bilder, Dokumente, Links und
  bei Bedarf freie HTML-Inhalte mit Live-Platzhaltern.
- **Layout:** ein übersichtliches Raster, pixelgenaue freie Platzierung oder
  ein Grundriss mit positionsbezogenen Pins.
- **Erscheinungsbild:** Themes, eigene Hintergründe, flexible Seitennavigation
  und eine mobile Ansicht für Smartphone und Tablet.

## In fünf Schritten zur eigenen Oberfläche

1. [FHEMWEB absichern und fhem-cms installieren](Voraussetzungen-und-Sicherheit).
2. [Eine Seite anlegen und Widgets hinzufügen](Erste-Schritte).
3. [Geräte und Readings auswählen](Widgets).
4. [Layout, Theme und Medien gestalten](Gestaltung-und-Medien).
5. Den Entwurf in der Vorschau prüfen und bewusst [veröffentlichen](Editor-und-Veroeffentlichen).

## Einfache Bedienung, klare Kontrolle

Du brauchst keinen HTML-Code, um Gerätewerte anzuzeigen oder dein Dashboard
anzuordnen. Der grafische Editor führt durch Geräte-, Reading- und
Widgetauswahl. Freies HTML ist eine optionale Ergänzung für besondere
Darstellungen.

Änderungen an Seiten und Widgets landen zuerst im **Entwurf**. Die Homepage
bleibt unverändert, bis du veröffentlichst. Assetmanager-Aktionen wie
Hochladen, Verschieben oder Löschen von Dateien gelten dagegen sofort.

Das CMS nutzt FHEMWEB für Anmeldung und Berechtigungen. Der Bearbeitungsmodus
ist keine Zugriffssperre: sichere FHEMWEB, bevor du das CMS im Netzwerk
bereitstellst.

## Schnell weiter

- [Widgets und ihre Anleitungen](Widgets)
- [Raster, freie Platzierung und Gruppen](Editor-und-Gruppen)
- [Systemstatus und Live-Eventmonitor](Systemstatus-und-Eventmonitor)
- [Graphen und historische Werte](Graphen)
- [Freies HTML und Bedingungen](Bedingungen-und-Freies-HTML)
- [Administration und sichere Löschung](Administration)

Zur [Installation](Installation) · [Erste Schritte](Erste-Schritte) ·
[Fehlerhilfe](Fehlerhilfe-und-FAQ)
