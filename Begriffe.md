# Begriffe

| Begriff | Bedeutung |
|---|---|
| FHEM-Device | Ein in FHEM definiertes Gerät oder logisches Objekt. |
| Reading | Ein Wert eines Devices, etwa `temperature`, `state` oder `battery`. Namen sind geräteabhängig. |
| Set-Befehl | Ein vom Device angebotener Schreibbefehl, beispielsweise zum Schalten. |
| CMS-Device | Ein FHEM-Device des Typs `fhemcms`, das eine eigene Oberfläche und eigene Daten verwaltet. |
| Seite | Ein Bereich der Oberfläche, z. B. „Wohnen“ oder „Energie“. |
| Widget / Kachel | Ein auf einer Seite platziertes Anzeige- oder Bedienelement. |
| Navigation | Das gemeinsame Navigationswidget für die Seiten eines CMS-Devices. |
| Live / Homepage | Die veröffentlichte Konfiguration der Oberfläche. |
| Entwurf | Gespeicherte, aber noch nicht veröffentlichte Änderungen an Seiten und Widgets. |
| Vorschau | Darstellung des Entwurfs ohne Editorwerkzeuge; nicht mit einer gefahrlosen Simulation aller Geräteaktionen gleichsetzen. |
| Asset | Eine im CMS abgelegte Bild- oder Dokumentdatei. |
| Stammordner | Oberste Ebene im Assetmanager. |
| Schema 5 | Speicherformat für Rasterseiten. Die Schema-Version ist nicht die Modulversionsnummer. |
| Schema 6 | Speicherformat für Freeform. Raster- und Freeform-Seiten können im selben CMS liegen. |
| Rasterdichte | Anzahl der Spalten für das grafische Positionieren; kein festes Pixelmaß. |
| Platzhalter | Ein Ausdruck wie `{{Garten:temperature}}`, der durch einen aktuellen Wert ersetzt wird. |
| `main` | Veröffentlichter, stabiler Projektstand. |
| `dev` | Entwicklungs- und Teststand; nicht automatisch für den produktiven Einsatz freigegeben. |

## Beispiel

`CMS` ist das CMS-Device. Auf dessen Seite „Garten“ liegt ein Wert-Widget.
Dieses liest das Reading `temperature` des FHEM-Devices `Aussensensor`.
Die drei Namen gehören zu unterschiedlichen Ebenen und müssen nicht identisch sein.

[Zur Startseite](Home) · [Erste Schritte](Erste-Schritte)
