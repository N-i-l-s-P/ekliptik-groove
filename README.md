# Ekliptik Groove

Rhythmus als Geometrie — Orbit · Studie · Riff.

Ein eigenständiges, interaktives Rhythmus-Instrument im Browser:
konzentrische Ringe, Polyrhythmus-Layer und Riff-Zyklen gegen den Takt,
mit synthetisierten melodischen und rhythmischen Stimmen, Presets,
eigenen Szenen, MIDI-, PNG- und JSON-Export.

## Technik

- Eine einzige statische Datei: `index.html` (HTML, CSS und JavaScript inline)
- Kein Build-Schritt, keine Abhängigkeiten, kein Backend, kein Login
- Web Audio API mit Lookahead-Scheduler, Canvas 2D
- Eigene Szenen werden lokal im Browser gespeichert (localStorage)
- Läuft auf Mac, Windows, iPhone und Tablet in modernen Browsern
- Audio startet erst nach einem Klick auf „Spielen“ (Browser-Regel)

## Lokal öffnen

`index.html` im Browser öffnen oder einen kleinen statischen Server starten:

```bash
npx serve .
```

## Deploy

Statisches Hosting genügt, zum Beispiel Vercel oder Netlify.
Konfigurationen liegen bei (`vercel.json`, `netlify.toml`).
Das Wurzelverzeichnis des Deployments ist dieser Ordner.

## In eine Landingpage einbetten

Als iframe einbetten, siehe `embed-snippet.md`.
Empfohlen: volle Breite, Höhe ca. 900–1100 px auf Desktop,
auf Mobilgeräten höher. Audio braucht einen Klick im iframe.

## Hinweise

- Der „Free Suno Tools“-Link in Kopf- und Fußzeile zeigt auf
  https://dein-song-beginnt-hier.netlify.app
- Export-Dateien (MIDI/PNG/JSON) werden lokal erzeugt und heruntergeladen.
