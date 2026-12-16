# Voraussetzungen und Sicherheit

## Voraussetzungen

- Eine laufende FHEM-Installation mit erreichbar konfiguriertem FHEMWEB.
- Ein aktueller Browser mit Unterstützung für moderne Weboberflächen.
- Schreibrechte für das FHEM-Betriebssystemkonto auf die CMS-Datenverzeichnisse.
- Für historische Graphen passende Aufzeichnungen in DbLog oder FileLog.

fhem-cms integriert sich direkt in die vorhandene FHEM-/FHEMWEB-Umgebung.
Du brauchst keine zusätzliche Datenbank, keinen eigenen Webserver und keinen
weiteren Node-/Backend-Server. Für den normalen FHEM-Betrieb musst du weder
Node.js installieren noch das Frontend selbst bauen. Die Updatequelle stellt
Modul und Browserdateien gemeinsam bereit.

## FHEMWEB schützt den Zugriff

Das CMS verwendet die bestehende FHEMWEB-Sitzung, CSRF-Prüfung und
Geräteberechtigungen. Eine eigene CMS-Anmeldung oder Benutzerrollen gibt es
nicht. Bearbeiter teilen sich den CMS-Entwurf; parallele Änderungen können
miteinander in Konflikt geraten.

**Der Ansichtsmodus und eine ausgeblendete Navigation sind kein Schutz.**
Sichere FHEMWEB und gegebenenfalls den vorgeschalteten Reverse Proxy, bevor
du das CMS außerhalb eines vertrauenswürdigen Netzes erreichbar machst.
FHEMWEB nicht ungeschützt ins Internet freigeben.

Prüfe insbesondere:

- ob Anmeldung und Berechtigungen für das verwendete FHEMWEB-Device aktiv sind;
- ob Benutzer nur die für sie erforderlichen FHEM-Geräte und Befehle erreichen;
- ob Fernzugriffe ausschließlich über einen abgesicherten Transport erfolgen;
- ob Proxy, Anmeldung und Verbindung nach einer Änderung weiterhin funktionieren.

Ein `allowed`-Device muss passend zu deiner FHEM- und WEB-Konfiguration
eingerichtet werden. Eine einzelne Zuordnung ersetzt keine vollständige
Zugriffskonfiguration; richte Anmeldung und Rechte nach der zu deiner
Installation passenden FHEM-Dokumentation ein.

## Live-Verbindung

Für schnelle Aktualisierungen nutzt das CMS bevorzugt eine WebSocket-
Verbindung zum FHEMWEB-Inform-Endpunkt. Ein Reverse Proxy muss
WebSocket-Upgrades und langlebige Verbindungen durchreichen. Ohne WebSocket
bleibt die Oberfläche bedienbar und lädt Werte regelmäßig per HTTP neu.
Schalte den FHEMWEB-Zugriffsschutz nicht ab, um eine Verbindung zu erzwingen.

## Medien und sensible Angaben

Lade nur Dateien hoch, die für die berechtigten CMS-Nutzer bestimmt sind.
Dokumente werden zum Download angeboten; eine Formatprüfung ersetzt keinen
Virenscanner. EXIF-Metadaten von Bildern können Standort- und Geräteangaben
enthalten. Entferne sensible Metadaten vor dem Upload, wenn sie nicht
weitergegeben werden sollen.

Veröffentliche keine Passwörter, Tokens, privaten Adressen, internen Links
oder unbereinigten Konfigurations- und Logdaten. Prüfe Gerätebefehle vor dem
Einsatz: Schaltaktionen in der veröffentlichten Ansicht können reale Geräte
bedienen.

Weiter: [Installation](Installation) · [Administration](Administration)
