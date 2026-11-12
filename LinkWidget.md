# LinkWidget

Ein LinkWidget enthält **1 bis 200 Linkkacheln**. Jede kann zu einer internen
CMS-Seite, einer externen Webseite oder einem Dokument führen.
Ideal für bildgestützte Raumwahl, Schnellzugriffe und Dokumentationen.

![Screenshot des LinkWidgets mit drei Linkkacheln](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/widget-links.png)

*Echtes Widget aus Version 1.6.1: zwei interne Seitenlinks und ein externer Link,
hier bewusst ohne optionale Kachelbilder.*

## Einstellungsdialog: LinkWidget

![Einstellungsdialog des LinkWidgets mit innerem Raster und Linkeigenschaften](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/dialog-links.png)

## Anlegen

1. **Bearbeiten → Widget hinzufügen → LinkWidget** öffnen.
2. Einen aussagekräftigen Widgettitel setzen.
3. Linkkacheln hinzufügen und jeweils auswählen.
4. Ziel, Linktext und optional ein Bild einstellen.
5. Kacheln im inneren Raster anordnen.
6. Speichern und später den Entwurf veröffentlichen.

Ein neuer Link verweist zunächst auf eine vorhandene CMS-Seite.
Vor Speichern für jede Kachel das tatsächliche Ziel prüfen.

## Zielarten

| Ziel | Verhalten |
|---|---|
| **Interne CMS-Seite** | Auswahl aus vorhandenen Seiten; Seitenwechsel im gleichen Fenster oder Popup, aktueller Ansichtsmodus bleibt erhalten. |
| **Externe Webseite** | Vollständige `http://`- oder `https://`-Adresse; gleiches Fenster, neuer Tab oder neues Fenster wählbar. |
| **Dokument aus Assetmanager** | Dokument auswählen; wird als Download angeboten. |

Bei externen Adressen sind Zugangsdaten in der URL und andere Protokolle nicht
erlaubt. Keine Kennwörter oder Zugriffstokens in Links eintragen.

Ein „neues Fenster“ ist eine Anforderung an den Browser. Dessen Einstellungen
können daraus einen Tab machen oder das Öffnen blockieren.

## Interne Seite als Popup

Seit Version 1.9.0 lässt sich bei internen Linkkacheln unter **Öffnen als**
**Popup (Modal)** statt Seitenwechsel wählen. Die Größen klein, mittel und groß
passen sich an die verfügbare Fläche an. Die bestehende Zielseite erscheint
mit Livewerten über der Hauptseite, ohne deren Seitenkontext zu verlassen.

**×**, Escape und ein Klick außerhalb schließen das Popup. Klicks im Inhalt
schließen es nicht. Ein weiteres Modal innerhalb eines Modals wird ausdrücklich
abgewiesen. Bestehende Links bleiben normale Seitenwechsel.

Einzelne Widgets als Modal-Inhalt und ein neuer navigationsfreier Seitentyp
sind **noch nicht enthalten**; siehe
[Folgeissue 157](https://github.com/stapetz/fhem-cms/issues/157).

## Linktext und Bild

Jede Kachel braucht einen **Linktext**, auch wenn er visuell ausgeblendet wird.
Er bleibt als zugängliche Beschriftung des Links erhalten.

Mit **Linktext anzeigen** ein-/ausblenden. Bei sichtbarem Text:

- Oberhalb des Bildes,
- Im Bild,
- Unterhalb des Bildes.

**Bild hinzufügen …** öffnet den gemeinsamen [Assetmanager](Assetmanager).
**Bild entfernen** entfernt nur den Kachelverweis, nicht die Datei.
Ein Upload bleibt auch bei anschließendem Abbrechen des Widgetdialogs gespeichert.
Ausgewählte Bilder erscheinen sofort auch auf den Kacheln im Bearbeitungsraster.

## Inneres und äußeres Raster

Es gibt zwei Ebenen:

1. Das **äußere LinkWidget** wird wie jedes andere Widget auf der CMS-Seite
   platziert und skaliert.
2. Die **Linkkacheln innerhalb** werden im Konfigurationsdialog angeordnet.

![Schematische Rasterebenen](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/linkwidget-raster.png)

*Prinzipgrafik mit Beispielen, kein Screenshot des Dialogs.*

Das innere Raster hat unabhängig vom Seitenraster **12 Spalten** und höchstens
**1000 Zeilen**. Bei vielen Kacheln scrollt der Bereich.
Ein feines Raster bleibt während der Bearbeitung sichtbar.

- Kachel am Griff verschieben.
- Unten rechts skalieren.
- Über ihre Beschriftung die Einstellungen auswählen.
- Keine numerischen Positionseingaben erforderlich.
- Überlappungen sind nicht speicherbar.

Seit Version 1.9.0 passt sich die äußere Größe beim Speichern an die belegten
inneren Kacheln an. Bestehende Widgets behalten ihren bisherigen Maßstab.
Müssen Nachbarn weichen, erscheint eine **Vorher-/Nachher-Vorschau** mit den
betroffenen Widgets. Erst **Platz schaffen und speichern** verschiebt sie nach
unten und speichert alles gemeinsam im Entwurf. Inhalte, Größen und horizontale
Positionen der Nachbarn bleiben erhalten; Navigation und andere Seiten ändern
sich nicht. **Zurück zur Linkbearbeitung** erhält die Eingaben, **Abbrechen**
schreibt nichts. Bei Seiten-/Höhengrenzen oder einer Navigationskollision muss
die Anordnung manuell angepasst werden.

## Speichern und Prüfen

**Speichern** übernimmt Ziele, Texte, Bilder und Positionen zusammen in den Entwurf.
**Abbrechen** verwirft die Dialogänderungen, nicht bereits hochgeladene Assets.
Die Homepage ändert sich erst mit Veröffentlichen.

Vor Veröffentlichung:

- Alle internen Ziele öffnen.
- Externe Links und Zielverhalten testen.
- Downloadlinks mit einem ungefährlichen Dokument prüfen.
- Kontrast von Text „im Bild“ kontrollieren.
- Schmale Ansicht und Tastaturbedienung prüfen.

## Seiten umbenennen oder löschen

Beim Umbenennen einer Seitendatei werden interne LinkWidget-Verweise mitgeführt.
Vor Löschen einer referenzierten Seite die entsprechenden Links ändern oder
entfernen. Damit werden tote interne Ziele vermieden.

[Textlinks](Text-und-Bilder) · [Assetmanager](Assetmanager) ·
[Seitenverwaltung](Seiten-und-Navigation)
