# Bedingungen und freies HTML

Für Anzeigen, Layout und Live-Werte brauchst du kein HTML: nutze die
grafischen Widgets und den [Textbaustein](Text-und-Bilder). **Freies HTML**
ist optional und richtet sich an alle, die eigene Markups und Bedingungen
gestalten möchten.

## Freies HTML öffnen

![Freies-HTML-Widget](images/handbuch/widget-fhem-html.png)
![Freies-HTML-Widget konfigurieren](images/handbuch/config-fhem-html.png)

Füge **Freies HTML** hinzu und bearbeite den Inhalt im Widgetdialog. Nutze
**Platzhalter suchen und einfügen**, um ein Gerät, ein Reading und optional
einen Filter auszuwählen. Das CMS setzt den Readingwert als Text ein und
aktualisiert ihn mit dem FHEM-Zustand.

Ein Platzhalter hat die Form `{{Device:reading}}`. Nützliche Geräteangaben
sind `@alias`, `@name` und `@type`. Diese Filter lassen sich kombinieren:

| Schreibweise | Wirkung |
|---|---|
| `{{Heizung:temperature|round(1)}}` | Rundet auf eine Nachkommastelle. |
| `{{Lampe:state|map(on=An,off=Aus)}}` | Ersetzt bekannte Zustände durch lesbare Texte. |
| `{{Wetter:temperature|suffix( °C)}}` | Hängt eine Einheit an. |
| `{{Sensor:reading|default(nicht verfügbar)}}` | Zeigt einen Ersatztext bei leerem Wert. |

Filter werden mit `|` getrennt und von links nach rechts angewendet. Weitere
Möglichkeiten sind `int`, `upper`, `lower`, `prefix(Text)` und `suffix(Text)`.
Die Einheit ist Beschriftung, keine Umrechnung.

## Bedingungen für Widgets und Inhalte

Der Bedingungsassistent kann die Sichtbarkeit eines ganzen Widgets steuern,
Textpassagen markieren oder einen Bereich in Freies HTML einfügen.

1. Öffne beim Widget die Sichtbarkeitsbedingungen, markiere im Texteditor
   eine Passage und wähle **Wenn …**, oder setze im HTML-Editor den Cursor
   an die gewünschte Stelle und wähle **Bedingten Bereich einfügen / bearbeiten**.
2. Wähle ein oder mehrere Geräte, Readings und Vergleichswerte.
3. Lege fest, ob die Regeln mit UND, ODER oder XOR verknüpft werden sollen.
   Für verschachtelte Bedingungen fasse Regeln in Gruppen zusammen und
   wähle deren Verknüpfung; mit NICHT kehrst du das Gruppenergebnis um.
4. Ergänze bei Bedarf einen Sonst-Zweig und prüfe das Ergebnis anhand der
   aktuellen Readingwerte.

Für Zahlen sind Größenvergleiche möglich; bei Texten kannst du Werte
vergleichen oder nach enthaltenem Text suchen. Der Assistent bietet auch
reguläre Ausdrücke an. Ein Widget kann bei nicht erfüllter Bedingung samt
seinem Platz verschwinden oder den Platz beibehalten. Im Texteditor bleibt
beim Entfernen einer Bedingung der Inhalt der beiden Bereiche erhalten.

![Bedingungsassistent](images/handbuch/bedingung.png)

Für feinere Gestaltung kann ein HTML-Element abhängig von einem Zustand eine
CSS-Klasse erhalten. Die Klassen legst du im Stylebereich derselben Kachel
an. Verwende eindeutige Readingnamen und prüfe sowohl zutreffende als auch
nichtzutreffende Zustände.

## FHEM-Befehle aus freiem HTML

Freies HTML kann validierte, deklarative Aktionen auslösen. Dazu ordnest du
einem unterstützten Element ein FHEM-Device und einen angebotenen Befehl zu.
Verwende dafür `set-device` und `set-cmd`, zum Beispiel in einem Button:

```html
<button type="button" set-device="Gerätename" set-cmd="Befehl">Aktion</button>
```

Diese Attribute stehen auch auf `div`, `span` und `a` zur Verfügung.
Parameter sind möglich, Befehlsverkettungen nicht. Der HTML-Editor prüft
die Angaben; eigene JavaScript-Eventhandler sind dafür nicht nötig und
bleiben gesperrt.

Eine Aktion wird erst in der normalen Live-Ansicht ausgeführt. Sie unterliegt
weiterhin FHEMWEB-Anmeldung, CSRF-Prüfung und den Berechtigungen der aktuellen
Sitzung. Kontrolliere die Wirkung des Befehls in FHEM, bevor du die Seite
veröffentlichst.

## Sicherer Inhaltscode

Das CMS prüft und bereinigt den Inhalt. Freie Skripte und ausführbare
Ereignishandler sind nicht Teil des Editors. Erlaubte HTML-, SVG- und
CSS-Möglichkeiten sind bewusst eingeschränkt; wird Inhalt abgelehnt, zeigt
der Dialog die beanstandete Stelle. Umgehe die Prüfung nicht.

Externe Bilder, Stylesheets, Karten oder eingebettete Seiten können
Verbindungen zu deren Anbietern herstellen. Binde nur Inhalte ein, denen du
vertraust, und beachte Datenschutz sowie FHEMWEB-Zugriffsschutz.

## Textbaustein oder HTML?

Nutze den Textbaustein für Überschriften, Absätze, Links, Bilder und Tabellen.
Er kann ebenfalls Live-Platzhalter enthalten. Freies HTML eignet sich, wenn
du Layout und Darstellung selbst strukturieren möchtest.

[Text, Bilder und Links](Text-und-Bilder) · [Alle Widgets](Widgets)
