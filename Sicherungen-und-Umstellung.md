# Sicherungen und Wiederherstellung

Eine CMS-Sicherung sollte zugehörige FHEM-Konfiguration, Seiten, Entwurf,
Sicherungen und Medien umfassen. Die im CMS angelegten Konfigurations-
sicherungen enthalten keine Kopie der Medien und ersetzen kein externes
Backup.

## Vor Änderungen sichern

Lege vor einer Aktualisierung, Datenübernahme, Wiederherstellung oder
Löschung eine externe Sicherung an. Bewahre CMS-Konfigurationen und
zugehörige Medien gemeinsam auf. Prüfe, dass du weißt, wie du die Dateien
wiederherstellst.

## CMS-Sicherung wiederherstellen

1. Öffne im Editor **Datei → Sicherungen / Wiederherstellung**.
2. Wähle eine Sicherung und lasse sie prüfen.
3. Vergleiche den gesicherten Stand mit der aktuellen Homepage.
4. Sichere den aktuellen Zustand extern, bevor du fortfährst.
5. Starte die Wiederherstellung bewusst und prüfe anschließend die Homepage.

Die Wiederherstellung ändert den Live-Stand. Ein vorhandener Entwurf kann
die Aktion blockieren; entscheide vorher, ob du ihn veröffentlichen oder
verwerfen willst. Eine Sicherung der Seiten stellt gelöschte Assets nicht
wieder her.

## Ältere Seitendaten übernehmen

Wenn der Editor eine Umstellung anbietet, erstelle zuerst eine vollständige
externe Sicherung. Lies die Bestätigung aufmerksam und beachte, dass sich
Positionen und Größen der Widgets ändern können. Prüfe danach jede Seite,
Navigation und Widgetzuordnung im Entwurf. Die Umstellung veröffentlicht
nicht automatisch.

Bei Fehlern nicht mehrfach auf den Umstellungsbefehl klicken. Sichere
Meldungen und Zustand prüfen und die [Fehlerhilfe](Fehlerhilfe-und-FAQ)
verwenden.

## Vollständiger Rückweg

Für einen Versions- oder Datenrückweg müssen Modul, CMS-Daten und Medien
zusammenpassen. Installiere nicht einfach ein älteres Modul über einen
neueren Datenstand. Stelle den zuvor gesicherten, zusammengehörigen Zustand
wieder her und kontrolliere ihn vor dem produktiven Einsatz.

[Administration](Administration) · [Dateien und Befehle](Dateien-und-Befehle)
