# Fehlerhilfe und häufige Fragen

## CMS-Seite bleibt leer oder lädt nicht

- Prüfe die FHEM-Ausgabe auf Modul- oder Dateizugriffsfehler.
- Öffne das CMS über den Link am CMS-Device und kontrolliere den FHEMWEB-Pfad.
- Lade die Seite hart neu, damit der Browser aktuelle Dateien verwendet.
- Wenn das Problem nach einem reinen Frontendupdate bleibt, nutze
  `set <CMS-Device> rebuild` und lade anschließend neu.
- Konfigurationen nicht löschen oder durch Neudefinition ersetzen, bevor
  Sicherung und Datenpfad geprüft sind.

## Werte aktualisieren sich verzögert

Das CMS nutzt WebSocket, sofern die Verbindung zum FHEMWEB-Inform-Endpunkt
zustande kommt. Ohne WebSocket bleiben Werte über regelmäßige HTTP-Abrufe
verfügbar, aber Aktualisierungen können später sichtbar werden. Prüfe
Anmeldung, FHEMWEB-Rechte und bei Reverse Proxys die Weiterleitung von
WebSocket-Verbindungen. Deaktiviere dafür nicht den Zugriffsschutz.

## Reading fehlt

Prüfe den exakten Gerätenamen und Readingnamen in FHEM. Kontrolliere, dass
das Reading einen Wert hat und das CMS-Device darauf zugreifen darf.
Wähle die Quelle erneut im Widgetdialog.

## Graph zeigt keine Daten

Ein Graph benötigt bereits in DbLog oder FileLog gespeicherte numerische
Werte. Prüfe, ob das gewünschte Reading protokolliert ist und der gewählte
Zeitraum Messpunkte enthält. Das CMS richtet keine Logging-Regeln ein.

## Gerät reagiert nicht

Prüfe in FHEM den für das Gerät angebotenen Befehl und die FHEMWEB-Rechte.
Bei Verbindungsabbruch nicht davon ausgehen, dass der Befehl nicht angekommen
ist. Kontrolliere den Gerätezustand in FHEM.

## Entwurf oder Speicherung unklar

Bei einer Konfliktmeldung oder unklaren Rückmeldung den Zustand neu laden und
prüfen, ob die Änderung bereits übernommen wurde. Nicht wiederholt speichern
oder mehrere Browserfenster zum Umgehen des Konflikts verwenden.

## Asset kann nicht gelöscht werden

Prüfe die Verwendungsanzeige des Assetmanagers. Entferne alle Bild- und
Dokumentverweise aus Widgets und Seiteneinstellungen, bevor du es erneut
löschst.

## Hilfe anfordern

Beschreibe FHEM- und CMS-Version, Browser, ausgeführte Schritte und die
bereinigte Fehlermeldung. Entferne Passwörter, Tokens, private Adressen,
Gerätekennungen und persönliche Messwerte aus Logs oder Screenshots.

[Installation](Installation) · [Updates](Updates-und-Versionen) ·
[GitHub-Issues](https://github.com/stapetz/fhem-cms/issues)
