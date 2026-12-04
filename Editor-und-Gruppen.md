# Editor, Layouts und Gruppen

Der Editor lässt dich Seiten visuell gestalten. Für den Einstieg genügt das
Raster; wenn du jedes Element frei platzieren möchtest, wechselst du zu einer
Freiformseite. Ein Floorplan ordnet Bedienelemente direkt einem Grundriss zu.

![Dashboard im Editor](images/handbuch/dashboard.png)

## Widgets hinzufügen und auswählen

Öffne **Einfügen → Widget hinzufügen**, suche den gewünschten Typ und
konfiguriere Gerät, Reading oder Inhalt. Alternativ wähle **Einfügen → Gerät
hinzufügen**, suche ein Gerät und entscheide dich anschließend aus den dazu
passenden Widgets.

![Widgetauswahl](images/handbuch/widget-auswahl.png)

Ein Klick auf eine Widgetkachel markiert sie. Die Werkzeuge zum Bearbeiten,
Kopieren, Verschieben oder Löschen erscheinen am Widget; **Stift** öffnet
seine Einstellungen. Der Verschiebegriff bewegt eine Kachel, der Griff unten
rechts ändert ihre Größe. Seiten und Widgets lassen sich kopieren, wenn du
einen vorhandenen Aufbau als Ausgangspunkt verwenden möchtest.

## Raster oder Freiform wählen

- **Raster:** Widgets rasten in Spalten und Zeilen ein. Verschieben und
  Skalieren hält die Kacheln geordnet und ist besonders für einheitliche
  Dashboards geeignet.
- **Freiform:** Widgets lassen sich frei auf dem Canvas positionieren und
  fein ausrichten. Die Seitengröße und die gemeinsame Navigation werden in
  den Seiteneinstellungen festgelegt.
- **Floorplan:** Ein Bild dient als Grundfläche; Pins bleiben dem Bild zugeordnet,
  wenn es in der Ansicht skaliert wird.

Die Layoutwahl erfolgt in den Seiteneinstellungen. Prüfe die Vorschau nach
einem Layoutwechsel und ordne bei Bedarf die Widgets neu.

## Widgets in Containern

![Ausgewähltes Widget in einer Container-Testanordnung](images/container/direkt-bearbeiten.png)

Mit **Einfügen → Container hinzufügen** legst du einen Container an. Der
Eckstift markiert ihn und zeigt seine Aktionsleiste; deren Stift öffnet die
Einstellungen. Ist ein Container ausgewählt, beziehen sich die Aktionen im
Menü **Einfügen** auf seinen Inhalt, andernfalls auf die Seite.

Ein ausgewähltes Widget lässt sich direkt in einen Container, innerhalb
desselben, in einen anderen Container oder zurück auf die Seite ziehen.
Bestehende Kinder weichen aus; beim Herausziehen rücken betroffene Kinder
nach oben. An sichtbaren Bildschirm- und Containerrändern scrollt der Inhalt
beim Ziehen. Die Ziehpunkte ändern die Größe eines ausgewählten Kindes.
Für tastaturbedienbare Positionierung steht zusätzlich der Strukturgriff
**↕** mit einem Dialog zur Verfügung.

Kinder derselben Inhaltsfläche lassen sich gemeinsam auswählen und
verschieben. Über Containergrenzen müssen sie einzeln bewegt werden.
Auf Grundrissseiten ist das Verschieben zwischen Container und Seitenfläche
derzeit nicht verfügbar. Im Smartphone-Hochformat erscheinen die Kinder
untereinander.

## Mehrere Widgets gruppieren

Auf Freiformseiten kannst du mehrere Widgets auswählen und gemeinsam bewegen.
Am Computer hältst du **Cmd** (Mac) oder **Strg** (Windows/Linux), während du
die Elemente anklickst. Auf Touchgeräten aktivierst du **Mehrfachauswahl** und
tippst die gewünschten Widgets an.

![Mehrfachauswahl und Gruppen](images/handbuch/gruppen.png)

Wähle **Gruppieren**, um die Auswahl zusammenzufassen. Ein Klick auf ein
Gruppenmitglied wählt künftig die gesamte Gruppe. **Gruppe aufheben** entfernt
nur die Gruppenzuordnung, nicht die Widgets. Gruppierte Elemente lassen sich
gemeinsam verschieben; ihre Größen änderst du einzeln, nachdem du die Gruppe
aufgehoben hast.

Mit **Auswahl aufheben** beendest du die Mehrfachauswahl. Das Verschieben
einer Gruppe ändert ihre Größen und Abstände nicht. Kopierte Widgets werden
nicht automatisch Teil der ursprünglichen Gruppe.

Auf Freiformseiten kannst du die ausgewählte Gruppe auch auf eine andere
Freiformseite übertragen. Passt sie dort nicht vollständig auf die Fläche,
bricht der Editor den Transfer ab, statt die Elemente unbemerkt zu verkleinern.
Für Floorplan-Seiten siehe [Floorplan einrichten](Floorplan-Kueche).

## Änderungen sicher prüfen

Alle Layoutänderungen bleiben zunächst im Entwurf. Nutze **Ansicht →
Vorschau**, kontrolliere die Bildschirmbreiten und veröffentliche erst, wenn
die Anordnung stimmt. Weitere Einzelheiten zum Entwurfsablauf stehen unter
[Editor, Entwurf und Veröffentlichung](Editor-und-Veroeffentlichen).

[Gestaltung und Medien](Gestaltung-und-Medien) · [Floorplan einrichten](Floorplan-Kueche)
