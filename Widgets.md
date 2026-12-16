# Widgets und ihre Möglichkeiten

Widgets verbinden deine Seite mit FHEM oder ergänzen sie um Inhalte. Öffne
**Einfügen → Widget hinzufügen**, um einen Typ auszuwählen. Mit
**Einfügen → Gerät hinzufügen** kannst du ein FHEM-Gerät suchen und dir
passende Widgets vorschlagen lassen.

![Widgetauswahl im Editor](images/handbuch/widget-auswahl.png)

## Device und Reading auswählen

Ein Klick auf ein Device- oder Readingfeld öffnet die zugehörige Auswahl
direkt. Die Reading-Suche erscheint unter dem Feld und findet auch Teile
eines Namens; mehrere Suchwörter müssen alle vorkommen. Abbrechen behält die
bisherige Auswahl. Bei geeigneten Widgets lassen sich Device, Reading und
Einheit gemeinsam wählen; fachliche Einschränkungen bleiben erhalten.
Einheiten können aus Vorschlägen gewählt oder frei eingegeben werden.

## Anzeigen und Zeit

| Widget | Aufgabe | Einrichtung und Anleitung |
|---|---|---|
| **Wert** (`fhem-value`) | Zeigt ein Reading mit Titel und optionaler Einheit. | Reading und Einheit wählen: [Wert, Uhr und Symbol](Wert-Uhr-und-Status#wert). |
| **Anzeigeinstrument** (`fhem-gauge`) | Zeigt ein numerisches Reading als Balken oder Halbkreis. | Bereich, Einheit und Verlauf: [Anzeigeinstrument](Wert-Uhr-und-Status#anzeigeinstrument). |
| **Uhr** (`fhem-clock`) | Zeigt Uhrzeit und wahlweise Datum und Wochentag. | Darstellungsoptionen: [Uhr](Wert-Uhr-und-Status#uhr). |
| **Symbol** (`fhem-icon`) | Wählt ein Symbol passend zum Readingzustand. | Zustände und Symbole festlegen: [Symbol](Wert-Uhr-und-Status#symbol). |
| **Tabelle** (`fhem-table`) | Stellt Readingwerte in beschrifteten Zeilen zusammen. | Geräte, Readings und Einheiten: [Tabelle und Solar](Tabelle-Diagramm-und-SolarFlow#tabelle). |
| **Diagramm** (`fhem-chart`) | Zeigt den Verlauf eines einzelnen Readings. | Quelle und Zeitraum: [Graphen](Graphen#diagramm-ein-reading). |
| **Graph** (`fhem-graph`) | Vergleicht mehrere historische Datenreihen. | Reihe, Diagrammart und Anzeige: [Graphen](Graphen#graph-mehrere-datenreihen). |
| **Wetter** (`weather`) | Zeigt aktuelles Wetter, Vorhersage und verfügbare Warnungen. | Datenquelle wählen: [Wetter](DWD-Wetter). |
| **Netzwerkkarte** (`network-map`) | Zeigt Geräte, bestätigte Verbindungen und Dienstlinks. | Netzwerk, Hierarchie und Dienste: [Netzwerkkarte](Netzwerkkarte). |
| **FHEM- und Systemstatus** (`system-monitor`) | Zeigt FHEM-Erreichbarkeit, Systemwerte und Logstatus. | Quelle und Detailansicht: [Systemstatus](Systemstatus-und-Eventmonitor). |
| **Anrufliste** (`fhem-calllist`) | Listet Anrufe mit ausgewählten Informationen. | FB_CALLLIST konfigurieren: [Anrufliste](Anrufliste). |

Die kompakten Smart Cards zeigen je nach Auswahl Sensorwerte, Kontaktzustände,
Batterie, Gerätestatus oder Raumklima. Wähle die passenden Geräte und Readings
und prüfe die Anzeige in der Widgetvorschau.

## Geräte bedienen

| Widget | Aufgabe | Einrichtung und Anleitung |
|---|---|---|
| **Thermostat** (`thermostat`) | Zeigt Ist- und Solltemperatur und erlaubt die Regelung. | Readings und Betriebsarten: [Thermostat](Thermostat-und-Steuerung#thermostat). |
| **Schalter** (`fhem-switch`) | Schaltet ein Gerät und zeigt seinen Zustand. | Ein-/Aus-Befehle auswählen: [Schalter](Thermostat-und-Steuerung#schalter). |
| **Taster** (`fhem-button`) | Sendet einen festgelegten Gerätebefehl. | Befehl und Beschriftung: [Taster](Thermostat-und-Steuerung#taster). |
| **Regler** (`fhem-slider`) | Ändert einen Zahlenwert über einen Schieberegler. | Befehl, Reading und Wertebereich: [Regler](Thermostat-und-Steuerung#regler). |
| **Wert auswählen** (`fhem-select`) | Setzt einen Eintrag aus einer begrenzten Werteliste. | Dropdown oder Schaltflächen: [Auswahl](Thermostat-und-Steuerung#wert-auswählen). |
| **Lichtsteuerung** (`fhem-light`) | Steuert ein geeignetes Licht mit Helligkeit und optional Farbe oder Weißton. | Readings und angebotene Befehle zuordnen: [Lichtsteuerung](Thermostat-und-Steuerung#lichtsteuerung). |

## Inhalte und Navigation

| Widget | Aufgabe | Einrichtung und Anleitung |
|---|---|---|
| **Textbaustein** (`text`) | Zeigt formatierten Text, Bilder und Tabellen. | Inhalte erstellen: [Text, Bilder und Links](Text-und-Bilder). |
| **Container** (`fhem-container`) | Ordnet Widgets in Kopf-, Inhalts- und Fußbereich an. | Platzierung und Verschieben: [Container](Editor-und-Gruppen#widgets-in-containern). |
| **Bild anzeigen / Slideshow** (`fhem-slideshow`) | Einzelbild oder Bildfolge aus lokalen Assets und Ordnern. | [Bildgalerie mit Screenshots und GIF](Bild-anzeigen-und-Slideshow). |
| **Freies HTML** (`fhem-html`) | Gestaltet eigene Inhalte und bindet Live-Readings ein. | Editorhilfe, Bedingungen und sichere Einbettung: [Freies HTML](Bedingungen-und-Freies-HTML). |
| **LinkWidget** (`fhem-link`) | Öffnet CMS-Seiten, Webseiten oder Dateien über Kacheln. | Ziele und Darstellung: [LinkWidget](LinkWidget). |

## Energie und Spezialgeräte

| Widget | Aufgabe | Einrichtung und Anleitung |
|---|---|---|
| **SolarFlow** (`fhem-solarflow`) | Visualisiert Leistungsflüsse zwischen PV, Haus, Netz und Speicher. | Readings zuordnen: [Tabelle und Solar](Tabelle-Diagramm-und-SolarFlow#solarflow). |
| **Solar und Energiefluss** (`fhem-solar-energy`) | Verbindet Energiefluss mit Erträgen mehrerer Anlagen. | Quellen und Ertragswerte: [Tabelle und Solar](Tabelle-Diagramm-und-SolarFlow#solar-und-energiefluss). |
| **VolvoConnect** (`fhem-volvoconnect`) | Zeigt Fahrzeugzustand und bereitgestellte Fahrzeugdaten. | Modulvoraussetzung und Einrichtung: [VolvoConnect](VolvoConnect-Widget). |

## Vor dem Speichern

Wähle nur Readings und Befehle, die dein Gerät tatsächlich bereitstellt.
Bei Bedienelementen prüfe in FHEM, was ein Befehl bewirkt. Das CMS legt keine
Geräte oder Readings an und ergänzt keine fehlenden Logdaten.
Widgetdialoge bieten eine Vorschau; optional lassen sich Titel und Untertitel
anzeigen. Die Konfigurationsvorschau sendet keine Gerätebefehle.

## Netzwerkkarte und Systemstatus

![Netzwerkkarte und Systemstatus](images/handbuch/netzwerk-system.png)

Die Netzwerkkarte zeigt erfasste Geräte; vor dem ersten Scan ist ein leeres
Inventar normal. Wird ein FritzSmart-Device gefunden, öffnet das Infosymbol
die FRITZ!Box-Informationen. Im Bearbeitungsmodus führt die Bestätigung zu
den Widgeteinstellungen; die Verknüpfung wird erst beim Speichern des
Widgetdialogs in den Entwurf übernommen. Im Lesemodus bleibt der Hinweis
informativ. Bestätigte Dienste erscheinen in den Gerätekacheln mit lokalem
Logo oder einem Kürzel aus dem bestätigten App-Typ. Die Legende zeigt sichtbare
Linienmuster für LAN, WLAN, Powerline und unbekannte Verbindungstypen. Kanten
werden nur für bestätigte Gerätebeziehungen gezeichnet. Statuswort und Punkt
stehen oben rechts; lange Namen bleiben innerhalb der Gerätekachel. Ein Klick
auf ein Dienstsymbol öffnet die bestätigte URL im konfigurierten Startmodus.
Routerdetails zu einer bekannten Mesh-UID werden erst beim Öffnen der
Gerätedetails gezielt nachgeladen. Bei der nutzerinitiierten Diensterkennung
zeigt der Dialog einen zentrierten Spinner. Nach einem vorübergehenden Fehler
beim FHEM-Neustart versucht die Karte begrenzt erneut, die Meshdaten zu laden.

Taster, Schieberegler und diskrete Wertauswahl bieten einen gemeinsamen Dialog
für Device und erlaubten Set-Befehl. Beim
Schieberegler bleibt das Reading separat. Die Auswahl ändert nur den Entwurf
und sendet keine Gerätebefehle. Diagramme wählen Device und geloggtes Reading
gemeinsam aus der gewählten Logquelle; Graph-Datenreihen verwenden dasselbe
Muster. Fehlende Logdaten oder Ladefehler verhindern die Übernahme.
SolarFlow verwendet den gemeinsamen Device-/Reading-Dialog im Mehrgeräte-Modus
für jedes Feld. Im Ein-Device-Modus wird die gemeinsame Quelle separat gewählt.
Alle Widgetdialoge zeigen außerdem ihre inaktive Vorschau mit der registrierten
Beschreibung. Die Vorschau steht rechts neben dem Formular, die Hilfe folgt direkt
 darunter und das Close-X bleibt getrennt davon. Auf Smartphones folgt die Vorschau
unter dem Formular.

![Widgetdialog mit Vorschau](images/handbuch/widgetdialog-thermostat.png)
Beim LinkWidget liegen Titel und Titeloption in „Allgemein“.

[Erste Schritte](Erste-Schritte) · [Editor und Gruppen](Editor-und-Gruppen)
