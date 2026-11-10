# Text, Bilder und Dokumentlinks

Das Textwidget verbindet redaktionelle Inhalte mit Bildern und aktuellen
FHEM-Werten. Geeignet für Raumüberschriften, Erklärungen, Tabellen und Anleitungen.

![Textwidget mit Solax-Bild, formatiertem Text und Live-Werten](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/widget-text.png?v=2)

*Vom Anwender bereitgestellte Aufnahme: Bild und Text stehen nebeneinander,
Live-Werte sind farbig hervorgehoben. Für die Dokumentation proportional
verkleinert und in denselben dunklen Bildrahmen eingebettet; der Inhalt bleibt
unverändert.*

## Einstellungsdialog: Text

![Einstellungsdialog des Textwidgets mit WYSIWYG-Werkzeugleiste](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/dialog-text.png)

*Der echte Einstellungsdialog zeigt hier einen separaten neutralen Beispieltext
mit Live-Platzhalter, nicht den Inhalt der Anwenderaufnahme.*

## Text bearbeiten

1. **Bearbeiten → Widget hinzufügen → Text** wählen.
2. Titel vergeben und bei Bedarf **Titel anzeigen** deaktivieren.
3. Inhalt im WYSIWYG-Editor eingeben.
4. Text markieren und formatieren.
5. Speichern; später den Entwurf veröffentlichen.

Die Werkzeugleiste bietet unter anderem Fett, Kursiv, Unterstrichen,
Durchgestrichen, Überschriften, Listen, Ausrichtung, Links und Tabellen.
Für Textfarbe oder Hervorhebung unter **Farbe** einen Farbwert wählen und
**Anwenden** benutzen; **Entfernen** nimmt die Farbformatierung zurück.

Die Widgettitelzeile folgt der gemeinsamen Widgetgestaltung.
Frei formatierte Überschriften im Textinhalt sind davon unabhängig.

## Live-Werte in Text einfügen

Den Cursor an die gewünschte Stelle setzen und **`{{ }}`** wählen.
Device suchen, Reading auswählen, Filter/Einheit einstellen und einfügen.
Im Editor erscheint ein grüner Baustein:

- Klick darauf öffnet die Auswahl zum Ändern.
- Entf entfernt ihn.
- Die umgebende Textformatierung lässt sich wie bei anderem Text verwenden.

Beispiel für einen Satz:

```text
Im Garten sind es {{Garten:temperature|round(1)|suffix( °C)}}.
```

In der normalen Ansicht wird der Platzhalter durch den aktuellen Wert ersetzt.
`Garten` ist ein Beispiel-Device.

Details zu Filtern und Schreibweisen: [Platzhalter und HTML](Platzhalter-und-HTML).

## Bilder einfügen

**Bild hinzufügen …** öffnet den gemeinsamen [Assetmanager](Assetmanager).
Dort ein bestehendes Bild auswählen oder eine Datei hochladen.
Standardmäßig sind PNG, JPEG und GIF bis 3 MiB erlaubt; die Administration
kann die Grenzen anpassen.

Bereits im LinkWidget verwendete oder früher hochgeladene Bilder stehen
auch hier zur Verfügung. Dateien gehören zum aktuellen CMS-Device.

### Ausrichtung und Größe

Ein Bild im Texteditor anklicken:

- Links, mittig, rechts oder volle Breite wählen.
- Einen aussagekräftigen **Alternativtext** vergeben.
- Am grünen Griff unten rechts die Größe ändern.
- Beim Ziehen bleibt das Seitenverhältnis erhalten; die Auflösung beträgt
  1 Prozent der Textbreite.
- Den Griff fokussieren und die vorgesehenen Pfeiltasten zur Größenänderung nutzen.

Nicht das Bildformat mit der Größe des äußeren Textwidgets verwechseln:
Das Widget wird separat im Seitenraster skaliert.

### Bild entfernen

Entfernen im Widget löscht nur den Verweis im Text.
Die Datei bleibt im Assetmanager, auch wenn sie in keinem Widget mehr sichtbar ist.
Eine echte Dateilöschung erfolgt separat dort mit Bestätigung und Verwendungsprüfung.

## Dokumente verlinken

Für PDF-, Office- oder andere freigegebene Dokumente die Dokumentauswahl im
Linkablauf verwenden. Der Assetmanager zeigt dann Dokumente statt Bilder.
Ein Dokument wird heruntergeladen, nicht als Office-Dokument im CMS ausgeführt.

Alternativ einen [LinkWidget-Dokumentlink](LinkWidget) anlegen.
Keine privaten Dateisystempfade als öffentliche Downloadadresse eintragen.

## Tabellen im Text oder Tabellenwidget?

- Eine **Texttabelle** eignet sich für frei gestaltete Inhalte und gemischten Text.
- Das **Tabellenwidget** bietet strukturierte Readingzeilen und optionale Summe.

## Grenzen

Eingefügte und gespeicherte Inhalte werden bereinigt.
Freie Skripte und fremde Bildquellen sind nicht vorgesehen.
Alte Markdown-Bausteine werden beim Bearbeiten umgewandelt; vor größeren
Überarbeitungen vorhandene Inhalte sichern.

[Assetmanager](Assetmanager) · [Platzhalter](Platzhalter-und-HTML)
