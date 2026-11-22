# Seiten und Navigation

Die Navigation ist ein eigenes Widget und gilt gemeinsam für alle Seiten
eines CMS-Devices. Sie ist nicht nur eine unveränderliche Leiste am Seitenrand.

## Seiten verwalten

1. Im Editor das Navigationswidget überfahren.
2. Das **Stiftsymbol** öffnen.
3. Im Dialog **Navigation bearbeiten** die Seiten verwalten.

Je Seite kannst du Dateiname, Seitentitel, Navigationsbeschriftung,
Sichtbarkeit und Größe der Navigationsschaltfläche einstellen.
Über **Neue Seite erstellen** ergänzt du weitere Seiten.

### Reihenfolge

Die Einträge am **≡-Griff** umsortieren; die dafür vorgesehenen Pfeiltasten
können ebenfalls verwendet werden. Anschließend speichern.

### Seite in der Navigation verbergen

Den Haken **Anzeigen** entfernen. Die Seite verschwindet aus der
veröffentlichten Navigation, bleibt im Bearbeitungsmodus gedimmt erreichbar.
Das eignet sich zur Vorbereitung oder als Parkplatz.

**Nicht als Zugangsschutz verwenden:** Eine ausgeblendete Seite kann über
ihren Link weiterhin erreichbar sein.

### Seiten löschen

Im aktuellen Editor zunächst die Widgets der Seite entfernen oder verschieben.
Leere Seiten lassen sich über die Seitenverwaltung löschen.
Interne LinkWidget-Verweise auf die Seite müssen vorher geändert oder entfernt
werden. Die letzte verbleibende Seite kann nicht einfach entfernt werden.

## Kioskseiten (seit 1.13.0)

Navigationseinstellungen sind auf jeder Seite erreichbar.
Je Seite **Im Kioskmodus anzeigen** aktivieren und speichern.
Nach **Datei → Entwurf veröffentlichen** zeigt die Live-Seite keine
CMS-Navigation. Im Editor bleibt sie erreichbar und farblich markiert.

Die gewünschte Seite im Editor öffnen und unter
**Bearbeiten → Seiteneinstellungen → Direkte Live-URL dieser Seite**
den Button **Live-URL kopieren** nutzen. Die URL ohne `mode=edit` normal
im Browser öffnen. Ein zusätzlicher Kioskparameter ist nicht nötig.
Kiosk blendet die CMS-Navigation aus, schaltet den Browser aber nicht
automatisch auf Vollbild. Es ist kein Zugriffsschutz.

## Ausrichtung und Größe

- **Horizontal:** Die Navigationspunkte bilden eine Zeile.
- **Vertikal:** Die Punkte stehen untereinander.
- Der aktive Punkt wird über die Hintergrundfarbe hervorgehoben; Schriftstil
  und Breite bleiben unverändert.
- Die Navigation selbst am Rastergriff verschieben und unten rechts skalieren.
- Beim Speichern eines Ausrichtungswechsels wird ihre äußere Größe passend
  zu den Punkten auf Rasterzellen aufgerundet.

Wird die gemeinsame Navigation vergrößert oder verschoben, können kollidierende
Widgets auf **allen Seiten** nach unten ausweichen. Änderungen werden gemeinsam
als Entwurf gespeichert. Verkleinern zieht diese Widgets nicht automatisch zurück.
Bei nicht auflösbarem Platzmangel wird die Änderung mit Fehlermeldung abgelehnt.

## Größe der Schaltflächen

Einzelgrößen je Eintrag sind möglich. Mit **Größe für alle Navigationspunkte**
gelten gemeinsame Werte, bis die Option wieder ausgeschaltet wird.
Automatische Größen sind ein guter Ausgangspunkt.

Pixelangaben beziehen sich auf eine Referenzbreite von 1200 Pixeln bei
Standardschrift. Sie skalieren mit der Oberfläche und sind keine Garantie
für eine unveränderte physische Größe auf jedem Bildschirm.

## Wann erscheint das Burger-Menü?

Passen die sichtbaren Navigationspunkte einschließlich Abständen nicht in den
verfügbaren Platz, erscheint das aufklappbare **☰-Menü**.
Entscheidend ist der tatsächliche Platz, nicht allein ein fester Gerätemodell-
oder Fensterbreitenwert.

Horizontal muss die gesamte Zeile hineinpassen. Vertikal müssen sowohl die
breiteste Schaltfläche als auch die Gesamthöhe passen.
Die Prüfung reagiert auch auf Drehen, neue Beschriftungen und geladene Schriften.

## Interne Links

Seiten werden über Hash-Routen wie `#/start` aufgerufen. Verwende für
Linkkacheln die Seitenauswahl des [LinkWidgets](LinkWidget), statt Seitenpfade
unnötig von Hand zu pflegen. Beim Umbenennen einer Seitendatei werden dessen
interne Seitenverweise automatisch mitgeführt.

Weiter: [Layout](Layout-und-mobile-Ansicht) · [LinkWidget](LinkWidget)
