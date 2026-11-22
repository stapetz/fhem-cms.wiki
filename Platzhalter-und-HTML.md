# Platzhalter und freies HTML

Platzhalter setzen aktuelle FHEM-Werte in Text oder erlaubtes HTML ein.
Werte werden als **Text**, nicht als ausführbarer HTML-Code eingesetzt.

## Suchen statt tippen

- **Textwidget:** Knopf **`{{ }}`** in der Werkzeugleiste.
- **Freies HTML:** **Platzhalter suchen und einfügen …**.

Device nach Name, Alias, Typ oder Raum suchen und ein Reading mit aktuellem
Wert auswählen. Optional Filter und Einheit einstellen. Im HTML-Dialog fügt
die Auswahl an der Cursorposition ein; **Als Element schreiben** verwendet
die unten beschriebene Attributform.

## Grundform

```text
{{Device:reading}}
{{Device:reading|filter}}
```

| Beispiel | Bedeutung |
|---|---|
| `{{Garten:temperature}}` | Reading `temperature` von `Garten`. |
| `{{Garten:@alias}}` | Alias des Devices; ohne Alias leer. |
| `{{Garten:@name}}` | Technischer Device-Name. |
| `{{Garten:@type}}` | Device-Typ. |

Die Namen sind Beispiele und müssen in deiner Installation existieren.
Für Device-Namen sind Buchstaben, Ziffern, `_`, `.` und `-` vorgesehen.
Je Kachel sind höchstens **20 verschiedene Devices** möglich.

Das Reading wird zuerst im Device, danach in seinen Kanälen gesucht.
Ein nicht vorhandener Wert erscheint als `–`, sofern kein geeigneter
Ersatztext gesetzt ist.

## Filter

Filter werden von links nach rechts mit `|` verkettet.

| Filter | Wirkung |
|---|---|
| `round(n)` | Auf 0 bis 6 Nachkommastellen runden. |
| `int` | Nachkommastellen abschneiden. |
| `upper`, `lower` | Groß-/Kleinschreibung. |
| `default(Text)` | Ersatztext für einen leeren Wert. |
| `prefix(Text)`, `suffix(Text)` | Text vor/hinter einen nicht leeren Wert setzen. |
| `map(on=An,off=Aus)` | Zugeordnete Werte ersetzen; andere unverändert lassen. |

Texte innerhalb der Filterklammern dürfen keine Zeichen `|`, `(`, `)`, `{`
oder `}` enthalten. Das sind keine frei ausführbaren Perl-/JavaScript-Ausdrücke.

```text
{{Garten:temperature|round(1)|suffix( °C)}}
{{Fenster:state|map(open=Offen,closed=Geschlossen)|default(unbekannt)}}
```

## Einheiten

Unter **Einheit hinter dem Wert** eine Einheit eingeben oder etwa `°C`, `W`,
`kWh` oder `%` aus den Vorschlägen wählen.
Eigene Einheiten sind bis 16 Zeichen möglich; Steuerzeichen und Filter-/HTML-
Trennzeichen sind nicht erlaubt.

Die Auswahl wird als letzter `suffix( Einheit)` mit führendem Leerzeichen
gespeichert. Beim erneuten Bearbeiten wird sie erkannt und ersetzt, nicht
immer weiter angehängt. Ein leeres Einheitenfeld entfernt sie.
Andere Filter wie `round(1)` bleiben erhalten.

**Beschriftung ist keine Umrechnung.** Das Anhängen von `kWh` wandelt Wh nicht um.

## Freies HTML einrichten

Seit 1.13.0 sind bis zu **50.000 Unicode-Zeichen** möglich. Auch leere
Inhalte lassen sich speichern, ohne die Freeform-Geometrie zu verlieren.
Bei Ablehnungen zeigt der Dialog Zeile/Spalte und einen begrenzten
Codeausschnitt mit markierter Problemstelle. **Zur Stelle im Code**
springt zur beanstandeten Stelle. **Geladene Codeprüfung** zeigt die
tatsächliche Browserversion, unabhängig vom FHEM-Internal `VERSION`.

Unterstützt sind SVG-Rechteckmaße, lokale `use`-/`clipPath`-/`mask`-Referenzen,
Gradienten, Patterns sowie passive `animate`-Elemente für Geometrie, Farbe
und Opazität. Für SVG-Geometrieanimationen `attributeType="XML"` verwenden.
CSS unterstützt unter anderem Bewegungspfade und `content` für
Pseudoelemente. Vollständige HTML-Blockkommentare in CSS werden akzeptiert.
Numerische Readings können geeignete SVG-Geometrie und CSS-Werte dynamisch
belegen, auch mit numerischem `default(0)`.

Es bleibt eine geprüfte Positivliste: keine freie Skriptausführung oder
Freigabe beliebiger externer SVG-Referenzen.
Die Standardwidget-Typografie verändert eigene Freehtml-Layouts nicht.

![Screenshot des Widgets Freies HTML](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/widget-html.png)

*Echtes HTML-Widget mit fiktiven Live-Werten und eigener Inhaltsüberschrift;
die zusätzliche Widgettitelzeile ist in diesem Beispiel ausgeblendet.*

### Einstellungsdialog: Freies HTML

![Einstellungsdialog des Widgets Freies HTML](https://raw.githubusercontent.com/wiki/stapetz/fhem-cms/images/dialog-html.png)

Unter **Einfügen → Widget hinzufügen → Freies HTML** einen erlaubten
HTML-Inhalt eingeben. Kein vollständiges HTML-Dokument mit `html`, `head`
oder eigenen Skripten einfügen.

```html
<h3>Garten</h3>
<p>Temperatur: <strong>{{Garten:temperature|round(1)}}</strong> °C</p>
<p>Luftfeuchte: {{Garten:humidity|int|suffix( %)}}</p>
```

## Alternative: Attribute wie in FTUI

Nur im freien HTML:

```html
<span device="Garten" reading="temperature" filter="round(1)|suffix( °C)"></span>
<div device="Lampe" reading="state" filter="map(on=An,off=Aus)"></div>
<h3 device="Garten" reading="@alias"></h3>
```

`device` und `reading` müssen zusammen angegeben werden. `filter` ist optional.
Der Wert ersetzt den Elementinhalt. Die Attributnamen heißen bewusst ohne
`data-`-Präfix. Beide Schreibweisen dürfen gemischt werden.

## Farben abhängig vom Zustand

```html
<style>
  .warm { color: #ff8a80; }
  .kalt { color: #7fb4ff; }
</style>
<div data-cms-class="Garten:temperature>=25:warm; Garten:temperature<10:kalt">
  Garten: {{Garten:temperature|round(1)|suffix( °C)}}
</div>
```

Syntax:

```text
Device:reading Operator Vergleichswert : Klassenname
```

Mehrere Bedingungen durch `;` trennen.
Erlaubte Operatoren: `=`, `!=`, `>`, `<`, `>=`, `<=`.
Sind beide Werte numerisch, erfolgt der Zahlenvergleich, sonst sind nur
Textvergleiche mit `=` bzw. `!=` vorgesehen.
Die im Widget definierten Klassen gelten für dieses Widget.

## Erlaubtes HTML

| Kategorie | Zulässig |
|---|---|
| Elemente | Passive Text-/Strukturelemente, Tabellen, `style`, `img`, `a`, `iframe` und statisches SVG; siehe die vollständige Positivliste unten. |
| Attribute | `class style title colspan rowspan data-cms-class device reading filter`, lokale IDs, passive `data-*`-/ARIA-Attribute sowie geprüfte Medien-/Link-/SVG-Attribute. |
| Länge | Höchstens 20.000 Zeichen. |

Attribute in **doppelten Anführungszeichen** schreiben.
`title` darf Platzhalter enthalten.

Seit 1.11.0 sind passive Strukturen, HTML-Kommentare, statisches SVG,
geprüfte Bilder/Links und sandboxgeschützte Iframes möglich.
Die CSS-Positivliste unterstützt Flex/Grid, Positionierung, Animationen,
Transformationen, Variablen und Gradienten; unbekannte Eigenschaften,
Funktionen und At-Regeln werden abgelehnt. `z-index` ist auf 100 begrenzt;
feste Elemente bleiben innerhalb der Kachel.

`url()` und `@import` dürfen lokale oder HTTP-/HTTPS-Ressourcen verwenden.
Diese Anfragen übertragen Daten an den jeweiligen Anbieter; nur
vertrauenswürdige Ressourcen einbinden. Der Browser kann unsichere
HTTP-Inhalte auf HTTPS-Seiten blockieren.

Skripte, Formulare, Ereignisattribute wie `onclick`, aktive SVG-Inhalte,
`javascript:`, `data:`, `srcdoc` und eigene Sandboxfreigaben bleiben gesperrt.
Ungültiger Code wird beim Speichern mit einem Fehler abgewiesen.

[Vollständige HTML-/CSS-/URL-Regeln und Beispiele](https://github.com/stapetz/fhem-cms/blob/main/docs/PLATZHALTER.md#erlaubter-code)
beschreiben auch numerische Inline-Styles, Bilder/Links aus Readings,
OpenStreetMap- und Grafana-Einbettungen sowie deren Datenschutzgrenzen.

### Lokale Live-Fahrzeugkarte

```html
<div id="fahrzeugkarte" data-map="vehicle"
  data-latitude="{{Volvo1:location_latitude}}"
  data-longitude="{{Volvo1:location_longitude}}"
  data-zoom="16" style="width:100%;height:220px"></div>
```

Leaflet und das Kartenmodul werden lokal geladen; Kartenkacheln kommen
von `tile.openstreetmap.org`. Der Dienst erfährt den dargestellten Bereich;
die Karte ist nicht offline. Ein weißes Auto markiert gültige Koordinaten.
Geänderte Koordinaten zentrieren neu, unveränderte Updates erhalten den
manuellen Zoom/Kartenausschnitt. Ungültige Werte entfernen die alte Markierung
und zeigen einen Hinweis. Das ist keine zusätzliche Live-Ortung des Fahrzeugs.

Für eine fertige Fahrzeugdarstellung ist das
[native VolvoConnect-Widget](VolvoConnect-Widget) meist einfacher.

## Fehler finden

- Exakte Schreibweise von Device und Reading prüfen.
- Das Reading zuerst in FHEM ansehen.
- Bei `–` Verfügbarkeit und Wert prüfen.
- Einfache Filterkette ohne Formatierung testen.
- Bei abgelehntem HTML erlaubte Elemente, Attribute und Anführungszeichen prüfen.

[Wertanzeige](Wert-Uhr-und-Status) · [Fehlerhilfe](Fehlerhilfe-und-FAQ)
