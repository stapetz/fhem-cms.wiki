# Wetter-Widget

Das Wetter-Widget zeigt aktuelle Wetterwerte, Vorhersagen und – sofern die
Quelle sie bereitstellt – Warnungen an.

![Wetter-Widget](images/handbuch/widget-weather.png)
![Wetter-Widget konfigurieren](images/handbuch/config-weather.png)

## Wetterquelle einrichten

1. Wähle **Einfügen → Widget hinzufügen → Wetter**.
2. Entscheide dich für eine bereitgestellte Wetterquelle: einen
   `DWD_OpenData`-Dienst oder ein geeignetes FHEM-Device.
3. Suche den gewünschten Ort oder wähle das Wetter-Device.
4. Lege fest, woher die aktuelle Temperatur kommt. Du kannst dafür ein
   geeignetes eigenes FHEM-Thermometer verwenden, wenn es verfügbar ist.
5. Stelle die Anzahl der Vorhersagetage und die gewünschten aktuellen
   Wetterdetails ein.
6. Prüfe die Kachel in der Vorschau und veröffentliche, wenn die Auswahl passt.

Die Quelle muss in FHEM eingerichtet und erreichbar sein. Eine
Temperaturquelle kann separat ausgewählt werden. Im Widget stehen je nach
Quelle aktuelle Werte, stündliche Verläufe, Vorhersage und Warnungen zur
Verfügung.

[Alle Widgets](Widgets) · [Erste Schritte](Erste-Schritte)
