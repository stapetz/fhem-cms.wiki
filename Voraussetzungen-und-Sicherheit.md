# Voraussetzungen und Sicherheit

## Technische Voraussetzungen

- **FHEM 6.5 oder neuer.** Die Projektanleitung nennt Featurelevel 6.5 und
  Perl 5.40 als getestete Umgebung, nicht als einzig mögliche Installation.
- Ein laufendes **FHEMWEB**.
- Ein aktueller Browser mit ES-Modulen, Web Components und HTML-Dialogen.
- Schreibrechte für das Betriebssystem-Konto von FHEM in den
  [CMS-Datenverzeichnissen](Dateien-und-Befehle).
- Für Diagramme: passende Aufzeichnung in **DbLog oder FileLog**.

Für den normalen FHEM-Einsatz müssen Anwender kein Node.js installieren und
kein Frontend selbst bauen. Die Updatequelle liefert die benötigten Dateien.

## FHEMWEB ist die Sicherheitsgrenze

Das CMS nutzt die bestehende FHEMWEB-Sitzung und deren CSRF- und Rechteprüfung.
Es gibt keine separate CMS-Anmeldung. Ohne wirksamen FHEMWEB-Zugriffsschutz
können erreichbare Benutzer unter Umständen Geräte schalten und Inhalte ändern.

**Weder eine ausgeblendete Navigation noch die Homepage ohne Editor ist eine
Zugriffssperre.** Der Parameter `?mode=edit` ist nur eine Ansichtsumschaltung.

### Warum keine eigene Benutzerverwaltung?

Das CMS ist bewusst kein klassisches Mehrbenutzer-CMS, sondern ein
leichtgewichtiges Frontend für schnell erstellte FHEM-Oberflächen samt
redaktionellen Texten. Eigene Konten, Rollen und persönliche Entwürfe sind
deshalb nicht Bestandteil des Kernumfangs. FHEMWEB übernimmt Anmeldung und
Zugriffsrechte; alle berechtigten Bearbeiter teilen sich den CMS-Datenbestand
und den Entwurf. Parallele Änderungen können Konflikte verursachen.

Eine eigene Berechtigungsweiterentwicklung wird getrennt in
[Issue #181](https://github.com/stapetz/fhem-cms/issues/181) geplant.
Das ist kein bereits vorhandener Schutz: Für den heutigen Betrieb müssen
FHEMWEB und gegebenenfalls vorgeschaltete Komponenten wirksam abgesichert sein.

Richte die FHEM-Anmeldung und die passenden Rechte ein, bevor du die
Oberfläche produktiv oder außerhalb eines vertrauenswürdigen Netzes einsetzt.
Die genaue Konfiguration hängt von deinen FHEMWEB- und `allowed`-Devices ab.
Verwende dafür die zu deiner Installation passende FHEM-Dokumentation.

### Beispiel für die Zuordnung eines allowed-Devices

```text
define allowedCMS allowed
attr allowedCMS validFor WEB
```

Dieses Beispiel stellt **noch keine vollständige Anmeldung** her. Zugangsdaten
und Rechte müssen zusätzlich korrekt eingerichtet werden. `WEB` ist hier ein
Beispielname; bei mehreren FHEMWEB-Devices die tatsächliche Zuordnung prüfen.
Basic-Auth-Zugangsdaten sind durch Base64 nicht verschlüsselt: für ungeschützte
Netze einen geschützten Transport verwenden.

## Empfehlungen für den Betrieb

- FHEMWEB nicht ungeschützt ins Internet freigeben.
- Zugangsdaten nicht in Links, Widgets, Screenshots oder öffentliche Issues eintragen.
- Eine separate Nur-Lese-/Bearbeiterrollenverwaltung im CMS nicht voraussetzen:
  zunächst sind CMS-Bearbeiter bei der Assetverwaltung gleichberechtigt.
- Auf Tablets oder Wanddisplays die tatsächlich gewährten FHEM-Rechte prüfen.
- Beim Verbindungsverlust keine erfolgreichen Schaltaktionen annehmen.

## Dateien und Metadaten

Dokumente werden nur als Download angeboten. Formatprüfung ersetzt keinen
Virenscanner. Öffne nur vertrauenswürdige Dokumente.

EXIF-Daten können Kamera-, Zeit- und **GPS-Informationen** enthalten. Das CMS liest
sie lokal im Browser, entfernt sie aber nicht aus der Originaldatei. Entferne
deshalb sensible Metadaten vor einem Upload, wenn andere Nutzer Zugriff erhalten.

## Vor Änderungen sichern

Vor Installation, Datenumstellung, Wiederherstellung und Versionswechsel eine
zusammengehörige Sicherung von FHEM-Konfiguration, CMS-Daten, Medien und Code
anlegen. Automatische CMS-Backups sichern nicht die komplette Installation.

Weiter: [Installation](Installation)
