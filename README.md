# Svenska – Schwedisch-Vokabeltrainer

## Enthaltene Vokabeln
Die App enthält **584 Einträge aus Kapitel 1–3** deiner drei Excel-Dateien:
- Kapitel 1: 222 Einträge
- Kapitel 2: 189 Einträge
- Kapitel 3: 173 Einträge

Die Originaleinträge, Grundformen, Grammatikangaben, englischen Bedeutungen, Wortarten und Seitenangaben wurden übernommen. Die Lernübersicht-Blätter wurden nicht importiert, weil der Lernstand in der App separat geführt wird.

**Wichtig:** In deinen drei Dateien gibt es keine deutsche Übersetzungsspalte. Deutsch ist daher zunächst leer. Du kannst Deutsch bei einzelnen Vokabeln ergänzen oder beim späteren Excel-Import eine Spalte „Deutsch“ hinzufügen.

## Lokal testen
Im Projektordner im Terminal:
```bash
python3 -m http.server 8000
```
Dann im Browser `http://localhost:8000` öffnen.

## Auf dem iPhone installieren
1. Projekt auf einen HTTPS-Host laden (z. B. GitHub Pages).
2. Die Seite in Safari öffnen und einmal vollständig laden.
3. Teilen → „Zum Home-Bildschirm“.
4. Danach kann die App nach dem ersten Laden auch offline genutzt werden.

## Neue Kapitel ergänzen
Unter **Verwalten → Neue Kapitel importieren** kannst du .xlsx, .xls, .csv oder JSON importieren.
Für Excel-Dateien verwendet die App SheetJS von jsDelivr. Deshalb muss beim ersten Laden der Excel-Lesehilfe eine Internetverbindung bestehen. Das eigentliche Lernen und die gespeicherten Vokabeln funktionieren nach dem Laden offline. Falls du später komplett offline importieren möchtest, können wir die Excel-Lesehilfe lokal in das Projekt aufnehmen.

Die Excel-Datei sollte eine Tabelle mit Spalten wie diesen enthalten:
- Schwedisch (Original)
- Grundform
- Flexion / Grammatik
- Englisch (Bedeutung)
- Wortart / Kategorie
- optional: Kapitel, Seite, Deutsch

## Lernstand
Vokabeln und Lernfortschritt werden lokal im Browser gespeichert. Erstelle regelmäßig ein Backup über „Sichern“. Wenn du Browserdaten löschst oder die App-Daten entfernst, kann der lokale Lernstand verloren gehen.

## Funktionen
- Kapitel einzeln oder kombiniert auswählen
- Schwedisch → Englisch und Englisch → Schwedisch
- Antwort eintippen, Multiple Choice oder zufälliger Wechsel
- Separater Verbmodus
- Lernstatus, Wiederholungsfälligkeit und Fehler-Markierung
- Wortsuche und Filter
- Neue Einträge einzeln hinzufügen oder Excel/CSV/JSON importieren
- JSON-Backup und Wiederherstellung
