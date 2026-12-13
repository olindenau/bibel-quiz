# 👑 Wer wird Bibel-Millionär?

Quiz-App zum Alten Testament für die Sonntagsschule (Kinder 8–12): 15 Fragen bis zur Million, zwei Sicherungen, drei Joker (50:50, Publikum, Bibel-Joker mit Schriftstelle), Pause-Taste zum Nachschlagen.

**Sprachen:** Deutsch, English, Español, Türkçe, فارسی (Persisch, rechts-nach-links).

## Struktur

```
public/
├── index.html          App-Logik + Oberfläche (einzige Logik-Datei)
├── i18n.js             UI-Texte in 5 Sprachen
└── questions/
    ├── de.js           200 Fragen Deutsch (Quelle)
    ├── en.js, es.js, tr.js, fa.js   Übersetzungen
```

Jede Fragen-Datei registriert sich unter `window.QUIZ_BY_LANG.<code>` und enthält 200 Objekte:
`{ q: Frage, o: [richtig, falsch, falsch, falsch], d: 1|2|3 (leicht/mittel/schwer), r: "Bibelstelle" }`.

Die App wählt die Sprache über URL-Parameter (`?lang=en`), gespeicherte Wahl (localStorage) oder Browser-Sprache; umschaltbar im Startbildschirm.

## Fragen bearbeiten / übersetzen

1. `public/questions/de.js` ist die Quelle (200 Fragen).
2. Änderungen immer in allen 5 Sprachdateien synchron halten (gleiche Reihenfolge, gleiche d-Werte).
3. Der Workflow prüft bei jedem Deploy automatisch: 5 Sprachen × 200 Fragen × 4 Optionen.

## Deployment

GitHub Actions deployt automatisch:
- Push auf `staging` → sofort auf den Staging-Worker (`bibel-quiz-staging`).
- Push auf `main` → Production (`bibel-quiz`), **erst nach manueller Freigabe** (GitHub-Environment `production`).

Einrichtung (einmalig):
1. Cloudflare API-Token (Vorlage „Edit Cloudflare Workers") erzeugen und als GitHub-Secret `CLOUDFLARE_API_TOKEN` hinterlegen.
2. GitHub-Environment `production` mit Required Reviewer anlegen.
3. `main` und `staging` pushen.

Vor jeder Freigabe die `STAGING-CHECKLISTE.md` durchgehen.

Lokal testen: einfach `public/index.html` im Browser öffnen (keine Build-Schritte nötig).
