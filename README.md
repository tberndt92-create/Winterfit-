# WinterFit – iPhone PWA (Version 0.1)

Eine kostenlose, lokale Web-App für die 12-wöchige Winterpause.

## Enthalten
- Übersicht mit Trainings- und Ernährungsindikatoren
- Trainings A/B/C mit Satzprotokoll (Gewicht, Wiederholungen/RIR als Text)
- Mahlzeitenfoto plus manuelle Zutaten-/Nährwertbestätigung
- Barcode-Produktabfrage über Open Food Facts (Internet erforderlich)
- Cardio, Schlaf und Mobility protokollieren
- Gewicht und Bauchumfang dokumentieren
- IndexedDB als lokaler Speicher; keine Konten, Cloud, Synchronisierung oder Backup-Funktion

## Wichtige Einschränkungen dieser ersten Version
- Fotos werden nicht automatisch durch KI analysiert. Zutaten, Portionsgrößen, Kalorien und Protein müssen manuell bestätigt/eingetragen werden.
- Barcode wird in dieser Version als Nummer eingegeben; ein Live-Kamerascanner ist noch nicht integriert.
- Die Trainingswoche ist derzeit eine manuell startende 12-Wochen-Struktur; automatische Kalenderperiodisierung und detaillierte Diagramme sind noch nicht umgesetzt.
- Open Food Facts ist eine gemeinschaftlich gepflegte Datenbank; Angaben können unvollständig oder fehlerhaft sein.
- Browser-Speicher kann von iOS verwaltet werden. Die App hat absichtlich keine Backup-Funktion.

## Kostenlos veröffentlichen
Diese Dateien sind eine statische Website. Du kannst sie in ein GitHub-Repository hochladen und GitHub Pages aktivieren. Für die spätere Aktualisierung wird nur der Code im Repository geändert. Persönliche App-Einträge werden nicht dorthin übertragen.

Nach Veröffentlichung:
1. App-URL in Safari öffnen.
2. Teilen antippen.
3. „Zum Home-Bildschirm“ wählen.
4. Über das neue WinterFit-Symbol starten.

Die App benötigt HTTPS, damit Offline-Speicherung und IndexedDB zuverlässig verfügbar sind.
