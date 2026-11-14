# VolvoConnect-Widget

Das VolvoConnect-Widget stellt die Daten des FHEM-Moduls
[VolvoConnect](https://github.com/stapetz/fhem-modules/blob/main/docs/volvo/README.md)
im fhem-cms dar. Voraussetzung ist ein eingerichtetes Device vom Typ
**VolvoConnect**; die Einrichtung des Moduls beschreibt dessen
[Installations- und Betriebsdokumentation](https://github.com/stapetz/fhem-modules/blob/main/docs/volvo/DOKUMENTATION.md).

![VolvoConnect-Widget im fhem-cms](images/volvoconnect-widget.png)

## Einrichten

Unter **Widget hinzufügen → VolvoConnect** oder **Gerät hinzufügen** ein Device
vom Typ **VolvoConnect** auswählen. Das Widget übernimmt die Readingnamen,
Einheiten und Gruppen des VolvoConnect-Modul-Dashboards automatisch; ein
manuelles Mapping ist nicht erforderlich.

## Darstellung

- Die kompakte Hauptkachel zeigt Akkustand und Restreichweite sowie den
  Verbindungsstatus des Moduls.
- Das **Informationssymbol ⓘ** öffnet die vollständige Fahrzeugansicht als
  Popup. Mit ausgeschalteter Option **Zeige Detaildaten im Popup** erscheinen
  alle freigegebenen Karten direkt auf der Seite.
- Die **Bildergalerie** zeigt Außen- und Innenansicht des Fahrzeugs, sofern
  die entsprechenden Bildreadings vorliegen; zwischen den Bildern kann
  gewischt oder per Tastatur gescrollt werden.

## Werte ein- und ausblenden

Einzelne Readings lassen sich mit den Augen-Symbolen ein- und ausblenden,
auch Akkustand, Reichweite und das letzte Update. **Übernehmen** speichert
Reihenfolge und Sichtbarkeit im CMS-Entwurf. Die Readings im
VolvoConnect-Modul bleiben dabei unverändert; ausgeblendete Werte bleiben dort
erreichbar und werden abgedimmt gezeigt.

## Hilfe im Dialog

Das **ⓘ neben dem Modulhinweis** im Widgetdialog erklärt das
VolvoConnect-Modul, seine Installation über die stabile FHEM-Updatequelle und
die anschließende Einrichtung des Volvo-Zugangs. Die vollständige
Moduldokumentation ist dort verlinkt.
