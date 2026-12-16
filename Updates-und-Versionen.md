# Updates einspielen

Aktueller dokumentierter Stand: **1.57.4** mit Netzwerkkarte,
Systemstatus, neuen Widgetdialogen mit Vorschau, [Containern](Editor-und-Gruppen#widgets-in-containern)
und [Anzeigeinstrument](Wert-Uhr-und-Status#anzeigeinstrument).

Aktualisiere fhem-cms über die Controls-Datei. Sie enthält das FHEM-Modul
und die dazugehörigen Frontenddateien.

```text
update all https://raw.githubusercontent.com/stapetz/fhem-cms/main/controls_fhem-cms.txt
```

Nach Änderungen am FHEM-Modul starte FHEM neu:

```text
shutdown restart
```

Wurden ausschließlich Browserdateien aktualisiert, genügt
**`set <CMS-Device> rebuild`**; danach die CMS-Seite im Browser neu laden.
Ein Neustart ist dann nicht erforderlich.

## Aktualisierung kontrollieren

1. FHEM-Ausgabe auf Updatefehler prüfen.
2. CMS-Device und Homepage nach dem Neustart öffnen.
3. Im Browser bei Bedarf hart neu laden, damit ältere Dateien aus dem
   Browsercache ersetzt werden.
4. Falls `update` keine Änderungen findet, kurz warten und die Controls-Datei
   erneut abrufen; der Updateindex kann nach einer Veröffentlichung etwas
   später aktualisiert werden.

`rebuild` erneuert die generierte Startseite, löscht aber weder Entwurf,
Sicherungen noch Medien. Es ersetzt keinen Neustart, wenn das FHEM-Modul
aktualisiert wurde.

Weiter: [Installation](Installation) · [Fehlerhilfe](Fehlerhilfe-und-FAQ)
