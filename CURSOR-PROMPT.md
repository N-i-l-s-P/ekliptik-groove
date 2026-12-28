# Cursor-Prompt: Ekliptik Groove auf GitHub, deployen, in Landingpage einbetten

Kopiere den folgenden Text in Cursor (Agent-Modus), nachdem du diesen
Ordner in Cursor geöffnet hast:

---

Du hast hier den Ordner `ekliptik-groove` mit einer fertigen statischen
Web-App: `index.html` ist die komplette App (HTML/CSS/JS inline, kein
Build, keine Abhängigkeiten), dazu `README.md`, `vercel.json`,
`netlify.toml`, `embed-snippet.md` und `.gitignore`.

Aufgaben, in dieser Reihenfolge:

1. **GitHub-Repository anlegen**
   - Initialisiere Git in diesem Ordner, falls noch nicht geschehen.
   - Erstelle ein neues GitHub-Repository namens `ekliptik-groove`
     (öffentlich, ohne README/License-Vorlagen, damit nichts kollidiert).
   - Committe alle Dateien mit der Nachricht
     `Ekliptik Groove: erste Version` und pushe auf `main`.
   - Zeige mir die Repository-URL.

2. **Deployen**
   - Deploye die App statisch, bevorzugt auf Vercel (alternativ Netlify),
     verbunden mit dem GitHub-Repository, sodass jeder Push auf `main`
     automatisch deployt.
   - Kein Build-Befehl, Output ist das Wurzelverzeichnis mit `index.html`.
   - Prüfe nach dem Deploy, ob die Seite lädt, der Titel
     „Ekliptik Groove — Orbit · Studie · Riff“ erscheint und die drei
     Modi Orbit, Studie und Riff sichtbar sind.
   - Zeige mir die Live-URL.

3. **In meine Landingpage einbetten**
   - Meine Landingpage ist https://dein-song-beginnt-hier.netlify.app
     (das zugehörige Projekt liegt lokal / auf GitHub; frage mich nach
     dem Pfad bzw. Repository, falls du es nicht findest).
   - Bette Ekliptik Groove dort als eigene Sektion oder Unterseite ein,
     mit dem iframe aus `embed-snippet.md` und der Live-URL aus
     Schritt 2. Überschrift: „Ekliptik Groove“, kurzer Satz darunter:
     „Rhythmus als Geometrie — Orbit, Studie, Riff. Direkt im Browser
     spielen, ohne Anmeldung.“
   - Achte auf responsive Höhe: Desktop ca. 1000 px, Mobil höher,
     kein doppeltes Scrollen, wo vermeidbar.
   - Committe und deploye die Landingpage-Änderung ebenfalls und zeige
     mir die URL der eingebetteten Sektion.

Wichtig:
- Ändere nichts am Code der App selbst (`index.html`), außer ich bitte
  ausdrücklich darum.
- Keine API-Keys oder .env-Inhalte anzeigen oder committen.
- Wenn ein Schritt meine Anmeldung oder Bestätigung braucht
  (GitHub, Vercel, Netlify), halte an und sage mir genau, was ich
  klicken muss.
