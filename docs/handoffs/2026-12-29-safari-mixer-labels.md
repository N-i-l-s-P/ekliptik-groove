# Handoff — Ekliptik Groove Safari-Mixer und Szenen-Update

**Stand:** 2026-12-29  
**Status:** Aktueller Production-Stand ist `afd825b` auf `main`. Safari-Labels, Szenen-Export, Modus-Import und Riff-Parallel sind live.  
**Workspace:** `/Users/nilspocklitz/Desktop/Cursor Projekte/ekliptik-groove`  
**Live:** https://ekliptik-groove.vercel.app/  
**Repo:** https://github.com/N-i-l-s-P/ekliptik-groove (`origin`, Branch `main`)  
**Vercel:** Projekt `ekliptik-groove`, Team `nilsp-projects`, Production-Branch `main`

Bei Konflikt: dieser Handoff, dann der Code. Analytics-Details bleiben in `docs/handoffs/2026-12-29-webanalytics.md`.

---

## Ziel

Zuerst die Mixer-Beschriftungen in Safari entzerren, ohne Chrome anzufassen. Danach die vom Nutzer abgelegte `index.html` unverändert live schalten: JSON je Preset oder Szene, Import in jeden Modus, Riff-Parallel, Stereo fest im Audio-Graphen.

## Ist-Stand

- `main` ist `afd825b`. Production liefert dieselbe Datei.
- Hall/Delay: Effekt-Fader `76px` (`index.html` Zeile 986). Delay-Zeiten als Noten `♩` `♪` `♪.` `♬` `♪³`, mit `aria-label` und `title` aus dem Textlabel (`DELAY_DIVISIONS`, Zeile 2218).
- Übrige Kanalzüge, nur Safari und `min-width:681px`: Karte `272px`, Fader `62px`, Send-Fader `52px`, `letter-spacing:0` (`index.html` Zeile 1131–1139).
- Safari-Erkennung: `@supports (hanging-punctuation: first)`. Chrome unterstützt das nicht. Chrome behält Karte `248px`, Fader `56px`, Send-Fader `46px`.
- iOS-Chrome und iOS-Firefox nutzen WebKit, deshalb greift dieselbe Regel dort.
- Unter `680px` bleiben die kurzen Mobil-Labels. Effekt- und Master-Karten sind von der Safari-Verbreiterung ausgenommen.
- Download-Knopf an jedem Preset und jeder Szene exportiert genau diesen Eintrag als JSON (`sceneExportData`, Zeile 2622).
- Import in einen anderen Modus übersetzt Bahnen, Tempo, Tonart, Effekte und Ansicht (`translateSceneSpec`). In den Riff schaltet der Import Parallel ein und die Klicks aus. Orbit/Studie zählen Umläufe, Riff zählt Viertel: 24 BPM Orbit werden 96 BPM Riff.
- Riff-Schalter `Parallel` in „Takt & Zellen“ (`parallelToggle`, Zeile 7921): Zellen A, B, C und Ending spielen jeden Takt; Kette und Morph pausieren.
- Busse und Master sind auf Stereo gepinnt (`pinStereo`, Zeile 3075), damit Safari den Ausgang bei Mono-Stimmen nicht auf links reduzieren kann. Analyser hängen nur als Abgriff daneben.
- Analytics bleibt: `window.va` und `/d0d0cd1d5d962abc/script.js`.
- Lokale Vorschau läuft auf `http://127.0.0.1:5192/`.

## Entscheidungen

- Zuerst nur Hall/Delay und Noten-Pills (`2fb6b57`), weil dort `DÄMPFUNG` und `FEEDBACK` in Safari zusammenliefen.
- Danach dieselben Kanal-Labels nur in Safari etwas weiter setzen (`2f367fd`). Chrome behält die bisherigen Abstände.
- Kein User-Agent-Sniffing. `@supports (hanging-punctuation: first)` trennt Safari von Chrome.
- Die neue `index.html` vom Nutzer kam unverändert auf `main` (`afd825b`). Safari-Regel und Analytics waren darin noch enthalten.
- Davor kam vom Nutzer der Mixer mit Sends, gemeinsame Ansicht und WAV-Export (`fd1f5bd`).

## Offen

- In Safari die Live-Seite hart neu laden und prüfen, ob `VOLUME`, `DECAY`, `REVERB` und `DELAY` getrennt stehen und der Ausgang stereo bleibt.
- Preview `https://ekliptik-groove-p1agrd709-nilsp-projects.vercel.app` war nur zum Auslesen des Analytics-Pfads. Löschen braucht eine ausdrückliche Freigabe.
- `vercel curl` hat einen Automation-Bypass für Deployment Protection angelegt. Widerrufen unter Deployment Protection, falls er nicht bleiben soll.
