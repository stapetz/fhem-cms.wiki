# DWD-Wetter

Unter **Widget hinzufügen → DWD-Wetter** stehen zwei Datenquellen zur Wahl:

- **DWD Online:** Ort oder Postleitzahl suchen und einen Treffer auswählen.
  Bright Sky liefert DWD-Daten und Warnungen; ein FHEM-Wettergerät ist dafür
  nicht nötig.
- **FHEM `DWD_OpenData`:** Ein vorhandenes Gerät auswählen, etwa wenn seine
  Readings auch in Automationen genutzt werden. Das Widget liest nur die
  vorhandenen Daten. Angezeigte Vorhersagewerte sind keine Stationsmessungen;
  Gerätewarnungen hängen von der konfigurierten Warnzelle (`alertArea`) ab.

## Ist-Temperatur bei DWD Online

- **Automatisch:** Das CMS prüft bis zu acht gemeldete SYNOP-Stationen in
  maximal 50 km Entfernung und verwendet die nächste mit einer
  Temperaturmessung aus den letzten 90 Minuten.
- **DWD-Station auswählen:** Entfernung, verfügbarer Messwert und Messzeit
  helfen bei der Auswahl.
- **Eigenes FHEM-Thermometer:** Gerät und numerisches Temperatur-Reading in
  °C wählen. Als Quellenname können Gerätename, FHEM-Alias oder eigener Text
  angezeigt werden. Das Reading bleibt in FHEM.

Fehlt bei der gewählten Quelle ein frischer Wert, verwendet das Widget
sichtbar die Automatik. Findet auch diese keinen frischen Messwert, bleibt
die Ist-Temperatur leer. Vorhersage, Warnungen und übrige Wetterwerte
ändern sich dadurch nicht.

## Details und Aktualisierung

Der Vorhersageort bleibt auch mit eigenem Widget-Titel sichtbar. **i** öffnet
Warntexte, Stundenwerte und die Tagesvorhersage. Die Stundentabelle scrollt
vertikal, ihre Kopfzeile bleibt bis zur letzten Zeile stehen. Weitere Werte
lassen sich pro Stunde aufklappen. Fehlende Warninformationen sind keine
Entwarnung.

Der Browser fragt bei erfolgreichem Abruf etwa alle fünf Minuten beim CMS
nach; gültige Antworten werden bis zu 15 Minuten zwischengespeichert.
Die Abfrage löst kein Update des FHEM-Wettergeräts aus.
