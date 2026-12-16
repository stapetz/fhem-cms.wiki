# Netzwerkkarte

Die Netzwerkkarte zeigt ein erfasstes Heimnetz innerhalb einer laufenden
FHEM-/FHEMWEB-Installation. Sie benötigt keine zusätzliche Datenbank, keinen
eigenen Webserver und keinen weiteren Node-/Backend-Server.

![Netzwerkkarte und Systemstatus](images/handbuch/netzwerk-system.png)

## Inventar und Hierarchie

- FRITZ!Box, Repeater, Switches, WLAN-Geräte und Powerline-Geräte werden in
  einer responsiven Karte dargestellt.
- Verbindungen werden nur für bestätigte Parents, Mesh-UID- oder eindeutige
  Gerätzuordnungen gezeichnet.
- LAN-Verbindungen sind durchgezogen, WLAN-Verbindungen gestrichelt und
  Powerline-Verbindungen gepunktet; unbekannte Beziehungen bleiben neutral.
- Geräte ohne bestätigten Parent bleiben getrennt, damit keine falsche
  Hierarchie angenommen wird.

## Dienste und Symbole

Bestätigte Dienste sind direkte Links zu ihren Oberflächen. Dienstsymbole haben
Touch-Ziele von mindestens 48 x 48 CSS-Pixeln. Lokale Hersteller-/Gerätesymbole
stehen für Apple-Geräte, Raspberry Pi und openWB bereit, ohne externes Asset.
Externe App-Logos werden nur bei aktivierter ausdrücklicher Freigabe geladen.

Ein Port allein beweist keine konkrete Anwendung. Eine Erkennung verwendet
positive Belege wie Seitentitel, Seiteninhalt, Server-Header oder einen
ausdrücklich bestätigten manuellen Eintrag.

## Bedienung

Die Karte kann verschoben und vergrößert werden. Mit der Gesamtansicht kehrt
sie in den vollständigen Ausschnitt zurück. Gerätedetails, Herstellerzuordnung,
Verbindungstyp und bestätigte Dienste lassen sich im Bearbeitungsmodus verwalten.
Der manuelle Netzwerkscan, die Herstelleraktualisierung und die Web-UI-Erkennung
führen nur auf ausdrücklichen Klick aus und starten keine automatischen
Hintergrundaktionen.

## Vorschau und Demo

In der öffentlichen Demo zeigt die Seite **Netzwerk & System** eine
repräsentative Karte mit FRITZ!Box, Switch, Raspberry Pi, openWB, Apple-Geräten
und NPM. Diese Daten sind simuliert; Scans und Geräteaktionen sind gesperrt.
