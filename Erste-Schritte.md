# Erste Schritte: dein Dashboard aufbauen

Du brauchst ein eingerichtetes [CMS-Device](Installation) und mindestens ein
FHEM-Gerät mit auslesbarem Reading. Die folgenden Schritte führen vom leeren
Entwurf zu einer veröffentlichbaren Startseite.

## 1. Editor öffnen

Wähle am CMS-Device **CMS starten**. Im Bearbeitungsmodus stehen die Menüs
**Datei**, **Bearbeiten**, **Einfügen** und **Ansicht** bereit. Bei einer
angebotenen Umstellung alter Seitendaten lies zuerst
[Sicherungen und Umstellung](Sicherungen-und-Umstellung).

![Geräte- und Bildschirmvorschau](images/handbuch/device-preview.png)

## 2. Einen Live-Wert hinzufügen

1. Wähle **Einfügen → Widget hinzufügen → Wert**.
2. Suche das passende FHEM-Gerät und wähle ein Reading.
3. Vergib einen verständlichen Titel und, falls nötig, eine Einheit.
4. Speichere das Widget.

Die Kachel zeigt nun den aktuellen Wert des gewählten Readings. Einzelheiten
zu Anzeigen und Bedienelementen findest du unter [Widgets](Widgets).

## 3. Seite ergänzen und ordnen

Füge über **Einfügen** eine Textkachel oder weitere Widgets hinzu. Ziehe eine
Kachel am Verschiebegriff an die gewünschte Stelle; mit dem Griff unten rechts
passt du die Größe an. Für den Anfang ist das Rasterlayout der einfachste Weg.
Die [Gestaltungsanleitung](Gestaltung-und-Medien) erklärt Layouts, Themes,
Hintergründe und mobile Ansichten.

## 4. Vorschau prüfen

Öffne **Ansicht → Vorschau**, um den Entwurf ohne Editorwerkzeuge zu prüfen.
Kontrolliere auf breiter und schmaler Ansicht, ob Titel und Inhalte lesbar
bleiben. Die Vorschau veröffentlicht nichts.

## 5. Veröffentlichen

Wenn alles stimmt, wähle **Datei → Entwurf veröffentlichen**. Öffne
**Zeige Homepage** oder lade eine bereits geöffnete Homepage neu.

> **Bedienelemente können reale Geräte steuern.** Prüfe Gerät, Befehl und
> FHEM-Rechte, bevor du eine Schaltaktion in der Live-Ansicht testest.

Weiter: [Editor und Veröffentlichung](Editor-und-Veroeffentlichen) ·
[Seiten und Navigation](Seiten-und-Navigation) · [Widgets](Widgets)
