# Editor, Entwurf und Veröffentlichen

## Drei Ansichten, zwei Konfigurationsstände

| Ansicht | Konfiguration | Bearbeitung |
|---|---|---|
| Homepage ohne Modusparameter | Live | Keine Editorwerkzeuge. |
| `?mode=edit` | Entwurf bzw. Ausgangsstand | Seiten und Widgets bearbeiten. |
| `?mode=preview` | Entwurf | Entwurf ohne Editorwerkzeuge ansehen. |

![Schematischer Ablauf von Entwurf und Veröffentlichung](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/entwurf-live.png)

*Ablaufgrafik, kein Screenshot der Benutzeroberfläche.*

Ein CMS-Device hat einen gemeinsamen Entwurf, nicht einen eigenen je Browser.
Die Oberfläche bindet Änderungen an den gelesenen Zustand. Meldungen über
veraltete Zustände oder konkurrierende Änderungen ernst nehmen; neu laden,
statt einen alten Dialog blind erneut zu speichern.

## Die Menüs im Editor

| Menü | Typische Aufgaben |
|---|---|
| **Datei** | Entwurf veröffentlichen/verwerfen, Assetmanager, Sicherungen und Wiederherstellung. |
| **Bearbeiten** | Seiteneinstellungen und gegebenenfalls globale CMS-Administration. |
| **Einfügen** | Widget hinzufügen und Gerät hinzufügen. Vorhandene Widgets können über ihre Bearbeitungsaktionen kopiert werden. |
| **Ansicht** | Vorschau, Rasteranzeige und Widgets automatisch anordnen. |

Seiten und Navigation über das Stiftsymbol des Navigationswidgets verwalten.
Seit 1.11.0 sind Einfügen und Ansicht nach Aufgaben getrennt.
Seit 1.13.0 liegen JSON-Import und -Export ausschließlich in der
[globalen Administration](Dateien-und-Befehle#zentrale-administration),
direkt je CMS-Bestandszeile; nicht im lokalen Dateimenü.
**Ansicht → Raster anzeigen** merkt die Präferenz pro Browser und CMS.
Das Raster erscheint nur bei der Bearbeitung, auch in inneren
Bearbeitungsrastern wie den VolvoConnect-Karten. **Ansicht → Vorschau**
blendet es vorübergehend aus; zurück im Editor ist es wieder wie eingestellt.
Escape schließt zuerst den obersten Dialog und verwirft dessen ungespeicherte
Eingaben, nicht gleichzeitig darunterliegende Fenster.

## Speichern ist nicht Veröffentlichen

- **Speichern** in einem Widgetdialog übernimmt dessen Änderungen in den Entwurf.
- **Abbrechen** verwirft die noch nicht gespeicherten Dialogeingaben.
- Verschieben und Skalieren werden automatisch als Entwurf gespeichert.
- **Entwurf veröffentlichen** ersetzt den Live-Stand durch den Entwurf;
  der bisherige Live-Stand wird gesichert.
- **Entwurf verwerfen** entfernt den Entwurf, nicht den Live-Stand.

Vor dem Veröffentlichen Inhalte, Links, Layout und responsive Ansichten prüfen.
Nach dem Veröffentlichen bestehende Homepage-/Vorschaufenster neu laden.

## Ausnahme: Assetmanager

Hochgeladene Dateien, Ordneränderungen, Umbenennungen, Verschiebungen und
Löschungen gelten **sofort**, unabhängig vom Entwurf.

Beispiel: Du lädst im LinkWidget-Dialog ein Bild hoch und brichst den
Widgetdialog ab. Der Link wird nicht gespeichert, die hochgeladene Datei
bleibt jedoch im Assetmanager.

## Werkzeuge am Widget

| Werkzeug | Wirkung |
|---|---|
| Punktgriff | Auf derselben Seite verschieben. |
| Ecke unten rechts | Größe ändern. |
| Stift | Einstellungen und „Widget löschen“. |
| ⇄ | Auf eine andere Seite verschieben; dort unter den vorhandenen Inhalten einordnen. |

Der Titel dient auch als Name in Verwaltungsdialogen. **Titel anzeigen**
blendet nur die sichtbare Titelzeile aus, nicht die interne Bezeichnung.

## Wenn eine Speicherung unklar endet

Während laufender Speicherung sind weitere Änderungen gesperrt. Bei
Verbindungsabbruch, Konflikt oder unklarer Bestätigung zuerst den Zustand
erneut laden. Nicht durch mehrere Tabs oder wiederholtes Klicken versuchen,
die Sperre zu umgehen.

Weiter: [Seiten und Navigation](Seiten-und-Navigation) ·
[Sicherungen](Sicherungen-und-Umstellung)
