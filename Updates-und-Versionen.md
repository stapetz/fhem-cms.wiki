# Updates und Versionen

## Stabile Version aktualisieren

Für den produktiven Einsatz die Quelle **`main`** verwenden:

```text
update all https://raw.githubusercontent.com/stapetz/fhem-cms/main/controls_fhem-cms.txt
shutdown restart
```

Falls die Quelle noch nicht registriert ist, vorher einmal:

```text
update add https://raw.githubusercontent.com/stapetz/fhem-cms/main/controls_fhem-cms.txt
```

Prüfe das FHEM-Updateprotokoll und danach das Internal `VERSION`.
Browserseiten anschließend vollständig neu laden; ein noch geöffneter Tab
kann alte JavaScript-Dateien behalten.

## Wann reicht rebuild?

| Änderung | Vorgehen |
|---|---|
| Das Perl-Modul oder zugehörige Perl-Helfer haben sich geändert | FHEM neu starten; zusätzliches `rebuild` ist normalerweise nicht nötig. |
| Ausschließlich Frontenddateien wurden geändert | `set CMS rebuild`, danach Browser hart neu laden. |
| Umfang unklar | Releasehinweise beachten; nach einem vollständigen Modulupdate neu starten. |

```text
set CMS rebuild
```

`rebuild` erneuert die generierte Startseite und die Versionsparameter der
Assetlinks. Es löscht weder Seiten noch Entwurf oder Backups.
Dieselbe Neuerzeugung erfolgt bei einem FHEM-Neustart.

## Entwicklungsstände

`dev` dient ausdrücklich Tests und kann unfertige Funktionen enthalten.
Ein `-dev` im Versionsnamen kennzeichnet einen Entwicklungsstand.
Für produktive Installationen nicht versehentlich beide Quellen parallel
für dieselben Dateien verwenden.

Nur wenn du bewusst einen Teststand installieren möchtest:

```text
update all https://raw.githubusercontent.com/stapetz/fhem-cms/dev/controls_fhem-cms.txt
shutdown restart
```

Ein anschließender Wechsel auf `main` ist kein garantierter Daten-Rollback.
Bei geänderten Datenformaten kann eine vollständige zusammengehörige
Sicherung erforderlich sein.

## Version 1.9.0

- [Seiten-Modals](LinkWidget) mit drei Größen, Livewerten und Schließen per
  Kreuz, Escape oder Hintergrundklick ohne Seitenwechsel.
- [Bildbearbeitung](Assetmanager) mit direktem Zuschnitt per Maus/Touch,
  Verkleinerung und Varianten; Originale bleiben erhalten.
- LinkWidget-Größe folgt den Kacheln. Bei Platzmangel zeigt eine Vorschau die
  nötigen Verschiebungen; erst die ausdrückliche Bestätigung speichert.
- Kachelbilder sind bereits im inneren Bearbeitungsraster sichtbar.
- Gesamte Rasterbreite nutzbar; Browserzoom passt den Editor weiter ein, statt
  einen horizontal scrollenden Canvas zu erzeugen.
- Verbesserte mobile Navigation, Hoch-/Querformat und Safe-Area-Ränder.
- Escape schließt die Geräte-Vorschau auch bei Fokus im Iframe.
- `VERSION` wird auch bei fehlgeschlagener Initialisierung gesetzt; allein
  belegt es keine erfolgreiche Initialisierung.

Schema 5 bleibt erhalten. Neue optionale Link- und Assetfelder können von
älteren Validatoren abgewiesen werden. Für Rollback Code, Konfiguration,
Assetkatalog und Dateien als zusammengehörige Sicherung wiederherstellen.

## Version 1.8.0

- [Theme-Manager](Theme-Manager) mit Liquid Glass, OLED Black und Catppuccin
  Mocha; das bisherige Dunkel heißt Forest Green.
- Seitenbilder für alle Themes, optional gemeinsam, sowie Liquid-Effekt,
  Transparenz und direkte Smartphone-Vorschau.
- [Anrufliste](Anrufliste) für FB_CALLLIST mit konfigurierbaren Spalten und
  1 bis 20 Anrufen.
- Smartphone- und Tabletansichten ohne horizontalen Raster-Scrollbar.

## Version 1.7.0

- Erststart-Assistent für leere CMS-Konfigurationen mit manueller Auswahl,
  Vorschau und einem begrenzten Magic-Modus.
- Erkannte Thermostate, Schalter und Messwerte werden passend vorgeschlagen;
  SolaxModbus-SolarFlow verwendet nur eindeutig zugeordnete Readings.
- Der Assistent speichert einen Entwurf und veröffentlicht nicht.
- Die Hervorhebung aktiver Navigationspunkte verändert deren Breite nicht.

Automatische Temperaturverläufe sind nicht enthalten und werden separat
weiterentwickelt.

## Version 1.6.1

- LinkWidget mit mehreren Bild-/Textlinks und grafischem innerem Raster.
- Gemeinsamer Assetmanager für Bilder und Dokumente.
- Ordner, Mehrfachupload, Drag-and-drop, Vorschau und EXIF.
- Verwendungsschutz und vereinheitlichte Dialoge.
- Einheitliche Titeldarstellung im Textwidget.

Nicht enthalten sind die spätere Assetsuche und die vollständige deutsche/
englische Gerätehilfe. Das Wiki beschreibt keine dieser offenen Arbeiten
als bereits verfügbar.

## Wenn das Update nichts lädt

Kurz nach einer Veröffentlichung muss die Controls-Datei noch automatisch
erzeugt werden. Einige Minuten später erneut prüfen; bei Bedarf Proxy- oder
Browsercache berücksichtigen. Keine einzelne Moduldatei ohne ihre zugehörigen
Frontenddateien austauschen.

Weiter: [Fehlerhilfe](Fehlerhilfe-und-FAQ) ·
[Sicherungen und Umstellung](Sicherungen-und-Umstellung)
