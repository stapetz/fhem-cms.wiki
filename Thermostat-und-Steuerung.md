# Thermostat und Steuerungswidgets

Steuerungswidgets verwenden FHEM-Befehle. Wähle nur Geräte und Aktionen, die
du bedienen möchtest, und kontrolliere die verfügbaren Set-Angebote in FHEM.

## Thermostat

![Thermostat-Widget](images/handbuch/widget-thermostat.png)
![Thermostat-Widget konfigurieren](images/handbuch/config-thermostat.png)

1. Füge **Thermostat** hinzu und wähle das Thermostatgerät oder den passenden
   Kanal.
2. Weise Readings für Isttemperatur und Solltemperatur zu.
3. Ordne bei Bedarf ein Ventil- oder Stellungsreading zu.
4. Wähle die angebotenen Betriebsarten und prüfe die Anzeige in der Vorschau.

Die Zuordnung hängt vom jeweiligen FHEM-Gerät ab. Fehlende Betriebsarten oder
Readings erscheinen nicht automatisch; verwende die passenden Einträge aus
deinem Gerät.

### Entwicklungsstand (`dev`)

Der folgende Thermostatdialog ist im Entwicklungszweig `dev` verfügbar und
noch nicht Teil einer stabilen Veröffentlichung:

- **Standard** verwendet erkannte Quellen. Unter **Erweitert** lassen sich
   Ist- und Solltemperatur, Luftfeuchtigkeit, Betriebsart, Batterie und bis zu
   20 Ventile getrennten Devices und Readings zuordnen. Dummys sind auswählbar;
   ein noch fehlendes Reading kann mit Warnung eingetragen werden und bleibt
   bis zum Eintreffen unbekannt. Die gemeinsame Suche bietet Gerätefilter und
   nennt das Feld, für das Device und Reading ausgewählt werden.
- Sollwert und Betriebsart können über getrennte Set-Devices und angebotene
   Befehle gesteuert werden. Device und Set-Befehl werden gemeinsam gewählt.
   Für freie Sollwertbefehle ohne Zahlenbereich
   lassen sich Minimum, Maximum und Schrittweite ausdrücklich eintragen.
   Bekannte Wertebereiche des Geräts haben Vorrang. Unpassende oder fehlende
   Befehle sperren die entsprechende Steuerung.
- Über **Ventil hinzufügen** lassen sich weitere Ventile ergänzen und mit den
   Pfeilen sortieren. Optional
   erhält jedes eine eigene Beschriftung; sonst erscheint der Alias des
   Quell-Devices oder dessen Name. Das X entfernt die Ventilzeile beziehungsweise
   eine optionale Anzeige aus dem Widget, nicht das Device oder Reading in FHEM.
- Die größere Vorschau ist inaktiv, wächst bei zusätzlichen Inhalten mit und
   sendet keine Gerätebefehle. Hilfe und Dokumentationslink stehen darunter.
   Luftfeuchtigkeit erscheint unter der Isttemperatur; interne Scrollleisten
   und die bisherigen Dialoggriffe zum Verschieben und Skalieren entfallen.

Prüfe die Zuordnungen zunächst im Entwurf. Geräteaktionen außerhalb der
inaktiven Konfigurationsvorschau können reale Geräte steuern.

## Schalter

![Schalter-Widget](images/handbuch/widget-fhem-switch.png)
![Schalter-Widget konfigurieren](images/handbuch/config-fhem-switch.png)

Wähle ein Gerät mit passenden Ein- und Ausschaltbefehlen und das Reading,
an dem der aktuelle Zustand erkennbar ist. Lege fest, ob eine Beschriftung
angezeigt werden soll. Teste das Verhalten erst in der Live-Ansicht und nur,
wenn der Schaltvorgang unbedenklich ist.

## Lichtsteuerung

Wähle ein geeignetes Lichtgerät und ordne ein Statusreading sowie die
angebotenen Ein- und Ausschaltbefehle zu. Wenn das Gerät passende Readings
und Set-Befehle bereitstellt, kannst du zusätzlich Helligkeit, Farbe,
Weißton und Presets konfigurieren. Prüfe die Zuordnungen vor dem Speichern;
die verfügbaren Funktionen hängen vom Gerät ab.

## Taster

![Taster-Widget](images/handbuch/widget-fhem-button.png)
![Taster-Widget konfigurieren](images/handbuch/config-fhem-button.png)

Wähle das Gerät und einen einzelnen angebotenen Befehl, der beim Betätigen
ausgeführt werden soll. Vergib eine klare Beschriftung, die die Aktion
verständlich macht. Ein Taster zeigt kein Ergebnis an, sofern du nicht
zusätzlich ein eigenes Werte- oder Statuswidget platzierst.

## Regler

![Regler-Widget](images/handbuch/widget-fhem-slider.png)
![Regler-Widget konfigurieren](images/handbuch/config-fhem-slider.png)

Wähle Gerät und numerischen Set-Befehl. Ordne das Statusreading zu und
kontrolliere den Wertebereich, den FHEM für den Befehl anbietet. Einheiten
ändern die gesendeten Zahlen nicht.

## Wert auswählen

![Auswahl-Widget](images/handbuch/widget-fhem-select.png)
![Auswahl-Widget konfigurieren](images/handbuch/config-fhem-select.png)

Dieses Widget eignet sich für Gerätebefehle mit einer festen Auswahl von
Werten. Wähle Gerät, Befehl und optional das Statusreading. Entscheide, ob
die Auswahl als Dropdown oder als Reihe von Schaltflächen erscheinen soll.
Wenn du eigene Beschriftungen einträgst, wird weiterhin der zugehörige
technische Wert an FHEM gesendet.

Freitextbefehle oder kontinuierliche Zahlenwerte gehören nicht in dieses
Widget; nutze dafür einen passenden Regler oder eine andere FHEM-Oberfläche.

## Sicher testen

Gerätebefehle werden in der veröffentlichten Homepage ausgeführt, nicht als
garantiert folgenlose Simulation. Prüfe Gerät, Befehl, FHEMWEB-Rechte und
Auswirkungen vor dem Veröffentlichen. Verbindungsfehler bedeuten nicht, dass
ein Gerät den Befehl sicher nicht erhalten hat.

[Alle Widgets](Widgets) · [Editor und Veröffentlichung](Editor-und-Veroeffentlichen)
