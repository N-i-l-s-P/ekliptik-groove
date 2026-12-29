# Handoff — Ekliptik Groove Web Analytics

**Stand:** 2026-12-29  
**Status:** Web Analytics ist live. Stand auf `main`: `f849a03`.  
**Workspace:** `/Users/nilspocklitz/Desktop/Cursor Projekte/ekliptik-groove`  
**Live:** https://ekliptik-groove.vercel.app/  
**Repo:** https://github.com/N-i-l-s-P/ekliptik-groove (`origin`, Branch `main`)  
**Vercel:** Projekt `ekliptik-groove`, Team `nilsp-projects`, Production-Branch `main`

Bei Konflikt: dieser Handoff, dann der Code.

---

## Ziel

Besuche der statischen Seite mit Vercel Web Analytics im Free-Plan zählen. Kein npm-Paket, kein Build-Schritt, keine Designänderung.

## Ist-Stand

- `index.html` lädt vor `</body>` die Queue `window.va` und `/d0d0cd1d5d962abc/script.js`.
- Der Pfad kommt aus `VERCEL_OBSERVABILITY_CLIENT_CONFIG` (`analytics.scriptSrc`) und braucht den führenden `/`. Die Seite ist einspurig, deshalb ist das fehlende Route-Tracking des HTML-Snippets unkritisch.
- `/_vercel/insights/script.js` und `/d0d0cd1d5d962abc/script.js` liefern nach dem Deploy das Skript. Ein Seitenaufruf hat `/_vercel/insights/view` ausgelöst.
- Abfrage danach: 2 Besucher, 2 Aufrufe.
- Lokale Vorschau `http://127.0.0.1:5192/` spielt die App weiter; die Vercel-Routen gibt es dort nicht.
- Editor-Stand davor: `d7db727` auf `main`.

## Entscheidungen

- HTML-Snippet statt `@vercel/analytics`, weil das Projekt eine einzelne `index.html` ohne Build ist.
- Eindeutiger Skriptpfad statt `/_vercel/insights/script.js`.
- Zuerst per `vercel deploy --prod` live geschaltet, danach Commit `f849a03` auf `main` gepusht. Der Git-Deploy `ekliptik-groove-iyvvnio3h` ist Production und liefert das Skript weiter aus.

## Offen

- Preview `https://ekliptik-groove-p1agrd709-nilsp-projects.vercel.app` war nur zum Auslesen des Skriptpfads. Löschen braucht eine ausdrückliche Freigabe; die URL ist per Vercel Authentication geschützt.
- `vercel curl` hat dabei einen Automation-Bypass für Deployment Protection angelegt. Widerrufen unter Deployment Protection, falls er nicht bleiben soll.
- Hobby: keine Custom Events und keine UTM-Auswertung. Das HTML-Snippet gruppiert nicht nach Route.
