# Layout, Titel und mobile Ansicht

## Seiteneinstellungen

Unter **Bearbeiten → Seiteneinstellungen**:

- **Theme** aus Forest Green, Hell, Liquid Glass, OLED Black und Catppuccin Mocha wählen.
- Widgetrahmen ein-/ausblenden.
- Globale **Titelausrichtung** links, zentriert oder rechts festlegen.
- Die **Rastergröße** wählen: 12, 24, 48, 96 oder 192 Spalten.

Die gemeinsamen Einstellungen wirken auf alle Seiten dieses CMS-Devices.
Sie werden als Entwurf gespeichert und erst durch Veröffentlichen live.
Hintergrundbilder, Liquid-Glass-Regler und die direkte Smartphone-Vorschau
beschreibt der [Theme-Manager](Theme-Manager).

### Widgettitel

Ohne eigene Einstellung sind die Titel linksbündig. Die gemeinsame Ausrichtung
gilt für die Widgettitel, nicht für Dialogüberschriften oder frei formatierte
Überschriften innerhalb von Text-/HTML-Inhalten.
Die Sichtbarkeit eines Titels wird weiterhin am einzelnen Widget eingestellt.

## Frei platzieren (Schema 6)

In den Seiteneinstellungen unter **Modus** zwischen **Raster (Standard)** und
**Frei (Pixelgenau)** wählen. Freie Widgets lassen sich verschieben, skalieren
oder über ihre Pixeleigenschaften einstellen. Beim Rückwechsel ins Raster
gehen die Pixelpositionen verloren; der Editor warnt vorher.

Die **Startseite** gibt Darstellungsgröße und Skalierung für Raster- und
Freeform-Seiten vor. Im Hochformat folgt die Stapelung der Leserichtung;
ein Hintergrundbild wird mittig zugeschnitten und nicht gekachelt.
Im Querformat wird die Fläche ausgenutzt. Navigationslinks bleiben sichtbar,
solange sie lesbar und bedienbar passen; sonst erscheint das Burger-Menü.

Vor der ersten Freeform-Veröffentlichung empfiehlt sich eine vollständige
Sicherung des CMS-Datenverzeichnisses einschließlich Medien. Für ein Rollback
auf eine Modulversion ohne Schema 6 reicht ein Code-Tag nicht aus:
FHEM anhalten und den gesicherten Stand aus der Zeit vor Freeform zusammen
mit der dazu passenden Modulversion wiederherstellen.

## Interaktiver Floorplan mit Pins (seit 1.14.0)

Auf Freeform-Seiten schaltet **Widgets als Pins darstellen** die kompakte
Darstellung ein. Ausgewählte Readings stehen direkt auf dem Grundriss;
die normale Widgetkarte wird erst für Details geöffnet. Prozentpositionen
beziehen sich auf die sichtbare Bildfläche, nicht auf den gesamten Bildschirm.
Einzelne Widgets dürfen normale Karten bleiben. Im mobilen Hochformat
werden vollständige Karten in Leserichtung dargestellt.

Im Editor Pins auswählen und verschieben oder ihre Prozentposition mit
Tastatur-Feinjustierung einstellen. Bearbeitungswerkzeuge erscheinen erst
nach Auswahl und bleiben mindestens 48 × 48 CSS-Pixel groß.

[Floorplan Küche: von der neuen Navigationsseite bis zum fertigen
Live-Grundriss, mit elf Screenshots](Floorplan-Kueche).

## Rasterdichte

Mehr Spalten erlauben feinere Schritte für Positionen und Größen. Die
Rasterdichte ist keine zusätzliche Bildschirmauflösung.
Widgets werden direkt im Editor verschoben und skaliert, nicht über
numerische Positionsfelder in den Widgetdialogen.

Der Rastermodus arbeitet mit dem präzisen Raster. Frühere
Layoutmodi wie „Fluss“, „Masonry“ oder „Frei“ aus älteren Anleitungen sind
nicht der hier beschriebene Arbeitsablauf.

## Automatisch anordnen

**Ansicht → Widgets automatisch anordnen** rückt die Widgets der aktuellen
Seite nach oben und links.

- Die Leserichtung bleibt erhalten: zeilenweise von links nach rechts.
- Größen und Inhalte ändern sich nicht.
- Andere Seiten und die gemeinsame Navigation bleiben unverändert.
- Leicht versetzte Nachbarn werden bei ausreichender Höhenüberdeckung als
  gemeinsame Zeile erkannt.
- Lücken können zugunsten der Reihenfolge bestehen bleiben.
- Die Anordnung landet sofort im Entwurf, nicht in Live.

Nutze das nach dem Entfernen großer Kacheln oder nach manuellen Umbauten.

## Desktop und Browserzoom

Bei gleicher Inhaltsbreite zeigen Editor, Vorschau und Homepage dieselben
Desktoppositionen und Proportionen. Navigation und Widgets skalieren gemeinsam
mit der Fensterbreite.

Seit Version 1.9.0 nutzt das Raster die gesamte verfügbare Inhaltsbreite,
abzüglich normaler Außenabstände und Safe-Area-Ränder. Auch bei Browserzoom
bleibt der präzise Editor vollständig eingepasst, ohne horizontalen
Raster-Scrollbar. Das ersetzt bewusst das frühere Zoomverhalten mit breiterem
Canvas. Ansicht und Vorschau können früher umbrechen; gespeicherte Positionen
und Proportionen ändern sich durch Zoom oder Fenstergröße nicht.

## Smartphone und Tablet

Auf schmalen Desktopansichten sowie in mobilen Ansichten ordnen Homepage und
Vorschau die Widgets in Leserichtung mit Zeilenumbruch an.
Smartphone- und Tabletansichten sowie deren Geräte-Vorschau sind an die
verfügbare Breite angepasst, sodass kein horizontaler Raster-Scrollbar entsteht.
Im schmalen Smartphone-Hochformat nutzen Widgets die gesamte verfügbare Breite;
im kurzen Querformat erhalten sie mindestens 40 Prozent. Im weiteren mobilen
Fluss wachsen Widgets mit ihrem Inhalt: Titel, Messwerte, Solar-Ertragskarten
und Summen bleiben sichtbar, statt einen unnötigen inneren Scrollbalken zu
erzeugen. Absichtlich scrollbare Tabellen/Listen und eigene HTML-Scrollbereiche
sind ausgenommen. Gespeicherte Desktopgrößen bleiben erhalten.
Liveupdates bauen unveränderte Inhalte nicht neu auf und erhalten die
Scrollposition; auch auf Safari und als Home-Bildschirm-App.

Die Navigation steht vor den Widgets. Vertikale Navigation wird auf mobilen
Geräten kompakt; horizontale Einträge werden bei knapper Höhe höchstens um
20 Prozent verkleinert, bevor das Burger-Menü erscheint. Das geöffnete Menü
liegt über den Widgets und belegt keinen zusätzlichen Rasterplatz.

Das Drehen des Geräts verändert **keine gespeicherten Rasterpositionen**.
Auch die gewählte Rasterdichte bestimmt nicht, ob die schmale Ansicht aktiv ist.

## Geräte-Vorschau

Oben rechts im Editor ein Smartphone-, Tablet- oder Desktopprofil wählen.
Die Drehfunktion wechselt Hoch-/Querformat. Damit prüfst du den responsiven
Entwurf, ohne Desktoppositionen zu überschreiben.
Escape schließt die Vorschau seit Version 1.9.0 auch bei Fokus in deren Inhalt.

Zum eigentlichen Positionieren wieder in den normalen Editor wechseln:
Dessen exaktes Raster bricht nicht automatisch um.

## Praktische Kontrolle

Vor Veröffentlichung:

- Lange Titel und große Messwerte prüfen.
- Breite und schmale Ansicht ansehen.
- Hoch- und Querformat testen.
- Burger-Menü öffnen und alle sichtbaren Seiten prüfen.
- Browserzoom ausprobieren.
- Auf dem Zielgerät nachladen; eine Simulation ersetzt nicht jeden Gerätetest.

[Widgetübersicht](Widgets) · [Beispielprojekt](Beispielprojekt)
