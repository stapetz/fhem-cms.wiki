# Dateien und Befehle

Für normale Änderungen Seiteneditor und Assetmanager verwenden. Direkte
Änderungen an CMS-Dateien können Live-Seite, Entwurf und Medienbestand
auseinanderbringen.

## Nützliche Befehle

Ersetze `CMS` jeweils durch den Namen deines CMS-Devices.

| FHEM-Befehl | Zweck |
|---|---|
| `get CMS url` | Zeigt den Homepagepfad. |
| `get CMS status` | Zeigt den CMS-Zustand und ob ein Entwurf vorhanden ist. |
| `get CMS backups` | Listet verfügbare Konfigurationssicherungen. |
| `set CMS rebuild` | Erzeugt die CMS-Startseite erneut. |
| `set CMS purge CMS` | Entfernt die gespeicherten CMS-Daten nach Bestätigung. |
| `delete CMS` | Entfernt die FHEM-Definition des CMS-Devices. |

`rebuild` löscht weder Seiten noch Entwurf oder Medien. Es ist kein Reset.
Das Kommando zum Löschen ist dagegen endgültig und nur nach einer geprüften
Sicherung zu verwenden.

## CMS vollständig entfernen

> **Achtung: Datenverlust.** Vor dem Löschen FHEM-Konfiguration, CMS-Seiten,
> Entwurf, Sicherungen und Medien vollständig sichern und die
> Wiederherstellungsmöglichkeit prüfen.

1. Den genauen Namen des zu entfernenden CMS-Devices prüfen.
2. CMS-Daten mit `set CMS purge CMS` löschen und die Bestätigung lesen.
3. Erst nach erfolgreichem Purge die FHEM-Definition mit `delete CMS`
   entfernen.

`delete CMS` allein lässt CMS-Dateien bestehen. Führe Purge nicht aus, um
einen Cache- oder Anzeigefehler zu beheben. Bei unklaren oder teilweise
fehlgeschlagenen Vorgängen zuerst Bestand und Sicherungen prüfen.

Weitere Details: [Administration](Administration) ·
[Sicherungen und Umstellung](Sicherungen-und-Umstellung)
