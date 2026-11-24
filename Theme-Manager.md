# Theme-Manager und Hintergrundbilder

Mit dem Theme-Manager gestaltest du die gesamte CMS-Oberfläche und siehst
Änderungen an der aktuellen Seite unmittelbar in einer Smartphone-Vorschau.

![Seiteneinstellungen mit Liquid Glass und Smartphone-Vorschau](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/theme-manager-1.8.0.png)

*Der echte Dialog mit einer lokal erzeugten Beispielseite ohne private Daten.*

## Theme wählen

1. Im Editor **Bearbeiten → Seiteneinstellungen** öffnen.
2. Unter **Theme** zwischen **Forest Green**, **Hell**, **Liquid Glass**,
   **OLED Black** und **Catppuccin Mocha** wählen.
3. Die Vorschau prüfen und **Speichern** wählen. Die Einstellungen liegen
   zunächst im Entwurf; erst **Veröffentlichen** macht sie auf der Homepage live.
   **Abbrechen** verwirft die Änderungen des Dialogs.

Das Theme gilt für alle Seiten des CMS-Devices. Das frühere „Dunkel“ heißt
jetzt „Forest Green“; bestehende Einstellungen bleiben erhalten. OLED Black
ist ohne eigenes Hintergrundbild schwarz.

## Ein Hintergrundbild für jede Seite oder für alle

Für jedes Theme kannst du über **Hintergrundbild auswählen** im Assetmanager
ein Bild für die aktuelle Seite wählen und über **Hintergrundbild entfernen**
wieder entfernen. Der Dialog zeigt Bildname und Ordner; fehlende Bilder oder
Katalogfehler werden dort gemeldet.

Auf der Startseite aktiviert **Bild auf allen Seiten verwenden** das gemeinsame
Bild der ersten Seite. Eigene Bilder der anderen Seiten bleiben gespeichert und
werden nach dem Ausschalten wieder verwendet. Wird die Seitenreihenfolge
geändert, liefert die neue erste Seite das gemeinsame Bild; ohne Bild erscheint
der Theme-Hintergrund. Verwendete Bilder sind im Assetmanager gegen Löschen
geschützt.

### Ausnahme für einen Floorplan (seit 1.14.0)

Auf jeder Nicht-Startseite kann **Hintergrundvererbung von der Startseite
überschreiben** aktiviert werden. Diese Seite verwendet dann ihr eigenes
Bild, obwohl die übrigen Seiten weiter das gemeinsame Bild erben.
Wird das eigene Bild entfernt, bleibt diese Seite bewusst ohne Bild.
Das Ausschalten der Ausnahme stellt die Vererbung wieder her.

So bleiben normale Seiten einheitlich, während ein Floorplan seinen
Grundriss erhält. Die **Hintergrund-Abdunklung** ist pro Freeform-Seite
einstellbar und liegt hinter den Widgets.
[Die bebilderte Anleitung zeigt Auswahl und Einstellungen](Floorplan-Kueche).

## Liquid Glass einstellen

Bei Liquid Glass steuern **Liquid-Effekt** und **Transparenz** Unschärfe,
Glanz und Durchsichtigkeit für alle Seiten. Die Vorschau im Dialog zeigt die
aktuelle Seite und das wirksame Hintergrundbild und aktualisiert sich beim
Verstellen der Regler. Eine hohe Transparenz kann die Lesbarkeit je nach Bild
verringern.

Auch Rahmen, Titelausrichtung und Rastergröße lassen sich im Dialog einstellen
und vor dem Speichern in der Smartphone-Vorschau prüfen. Die Vorschau ersetzt
nicht die Prüfung auf dem tatsächlichen Gerät.

[Layout und mobile Ansicht](Layout-und-mobile-Ansicht) ·
[Assetmanager](Assetmanager) · [Editor und Veröffentlichen](Editor-und-Veroeffentlichen)
