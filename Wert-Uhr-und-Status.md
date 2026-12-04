# Wert, Anzeigeinstrument, Uhr und Symbol

Diese Widgets liefern kompakte Anzeigen für aktuelle Werte und Zustände.
Füge sie über **Einfügen → Widget hinzufügen** hinzu und wähle im Dialog
Gerät und Reading aus deiner FHEM-Installation.

## Wert

![Wert-Widget](images/handbuch/widget-fhem-value.png)
![Wert-Widget konfigurieren](images/handbuch/config-fhem-value.png)

1. Wähle **Wert** und das FHEM-Gerät.
2. Wähle das Reading, dessen Inhalt erscheinen soll.
3. Vergib einen verständlichen Titel.
4. Trage bei Bedarf eine Einheit ein, etwa `°C`, `W` oder `%`.

Die Einheit ist eine Beschriftung und rechnet den Wert nicht um. Fehlt der
Wert, zeigt das Widget einen Hinweis statt einer erfundenen Zahl.

## Anzeigeinstrument

![Anzeigeinstrument als Balken und Halbkreis mit neutralen Beispielwerten](images/anzeigeinstrument/darstellung.png)

Wähle **Anzeigeinstrument** und ein Device mit einem numerischen Reading.
Im Dialog bestimmst du Balken oder Halbkreis, Minimum und Maximum, eine
optionale Einheit sowie die Farben des Verlaufs. Liegt der Messwert außerhalb
des eingestellten Bereichs, bleibt sein tatsächlicher Wert sichtbar; nur die
grafische Füllung endet am Rand. Fehlende oder ungültige Werte und bekannte
Offline- oder veraltete Zustände werden angezeigt.

Der Farbverlauf hat keine automatische Sicherheits- oder Warnbedeutung.
Das Anzeigeinstrument ist rein lesend und sendet keine Gerätebefehle; ein
schreibender Rundregler ist noch nicht enthalten.

## Uhr

![Uhr-Widget](images/handbuch/widget-fhem-clock.png)
![Uhr-Widget konfigurieren](images/handbuch/config-fhem-clock.png)

Wähle eine digitale oder analoge Anzeige. Aktiviere Datum und Wochentag,
wenn sie in die Kachel gehören. Passe anschließend die Größe so an, dass
Zeit- und Datumszeile gut lesbar sind.

## Symbol

![Symbol-Widget](images/handbuch/widget-fhem-icon.png)
![Symbol-Widget konfigurieren](images/handbuch/config-fhem-icon.png)

Wähle Gerät und Reading, danach ordne den relevanten Zuständen passende
Symbole zu. Nutze die Symbolauswahl und kontrolliere in der Vorschau, ob
auch nicht zugeordnete oder wechselnde Zustände verständlich bleiben.

Ein Symbol zeigt einen Zustand an; zum Schalten verwende ein
[Schalter- oder Taster-Widget](Thermostat-und-Steuerung).

[Alle Widgets](Widgets) · [Systemstatus](Systemstatus-und-Eventmonitor)
