# Staging-Checkliste: Bibel-Quiz (Wer wird Bibel-Millionär?)

Staging-URL: `https://bibel-quiz-staging.<deine-workers-subdomain>.workers.dev`
Production-URL: `https://bibel-quiz.<deine-workers-subdomain>.workers.dev`

Vor jeder Production-Freigabe auf Staging prüfen:

## Grundsätzliches
- [ ] Seite lädt ohne Fehler in der Konsole (F12)
- [ ] Alle 5 Sprachen erscheinen in der Sprachwahl (Deutsch, English, Español, Türkçe, فارسی)

## Sprachen & Fragen
- [ ] Jede Sprache startet eine Runde; Frage 1 erscheint
- [ ] Sprache über URL testen: `?lang=en`, `?lang=es`, `?lang=tr`, `?lang=fa`
- [ ] Persisch (fa): Schrift rechts-nach-links, Vazirmatn-Schriftart lädt
- [ ] Nach Antwort erscheint die Schriftstelle in der jeweiligen Sprache

## Spiellogik
- [ ] Richtige Antwort: grün, Schriftstelle sichtbar, Weiter nach ~2,5 s
- [ ] Falsche Antwort: rot, richtige grün, Runde endet mit gesicherten Punkten
- [ ] Sicherungen: nach Frage 5 (2.000) und Frage 10 (64.000)
- [ ] Joker: ✂️ 50:50 blendet 2 falsche aus · 👥 Publikum zeigt Balken · 📖 Bibel-Joker zeigt Schriftstelle
- [ ] ⏸ Pause stoppt den Weiter-Sprung, ▶ Weiter führt fort
- [ ] Aufhören sichert die bisherigen Punkte
- [ ] Million-Sieg: Konfetti + Sieger-Anzeige

## Nach dem Deploy
- [ ] Production-URL prüfen (Hard-Refresh Strg+F5 bei altem Stand)
