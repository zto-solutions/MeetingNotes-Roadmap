# Mitschrift – Roadmap

Diese Datei zeigt, woran an **Mitschrift** gearbeitet wird, was geplant ist und was schon umgesetzt
wurde. Mitschrift ist eine portable Windows-App zum Aufnehmen, Transkribieren und Auswerten von
Besprechungen, vollständig lokal.

Die App zeigt die Roadmap unter **Rückmeldung › Roadmap**. So sehen Nutzende, was kommt, und
melden bekannte Wünsche nicht doppelt.

## Wie die App die Roadmap lädt

- Jede Version von Mitschrift bringt den Stand ihrer Erstellung mit.
- Ist das Internet erlaubt, lädt die App beim Öffnen der Seite höchstens alle sechs Stunden die
  Datei [`roadmap.json`](roadmap.json) aus diesem Repository. Dabei sendet sie keine Daten.
- Im Offline-Modus oder mit `"roadmap_abgleich": false` in der IT-Richtlinie (`policy.json`)
  lädt sie nichts und zeigt den mitgelieferten Stand.
- Der Inhalt wird nur als Text angezeigt; HTML oder Markdown wird nicht ausgewertet.

## Format von `roadmap.json`

```json
{
  "schema": 1,
  "updated_at": "2026-12-11T12:00:00Z",
  "items": [
    {
      "id": "R-010",
      "title": "Volltextsuche über alle Besprechungen",
      "description": "Transkripte, Zusammenfassungen, Notizen und Aufgaben durchsuchen.",
      "status": "planned",
      "area": "Bibliothek",
      "version": "0.9",
      "kind": "feature"
    }
  ]
}
```

| Feld | Pflicht | Bedeutung |
| --- | --- | --- |
| `schema` | ja | immer `1` |
| `updated_at` | ja | Datum und Uhrzeit nach RFC 3339; eine neuere Angabe als die mitgelieferte ersetzt diese in der App |
| `id` | ja | eindeutige Nummer, z. B. `R-010` (höchstens 60 Zeichen) |
| `title` | ja | kurzer Titel (höchstens 200 Zeichen) |
| `description` | nein | Beschreibung (höchstens 2000 Zeichen, Zeilenumbrüche erlaubt) |
| `status` | ja | `in_progress` (In Umsetzung), `planned` (Geplant), `considering` (In Prüfung), `done` (Umgesetzt), `declined` (Nicht geplant) |
| `area` | nein | Bereich der App, z. B. „Aufnahme“ |
| `version` | nein | Version, mit der es kam oder kommen soll |
| `kind` | nein | `feature`, `improvement` oder `bug` |
| `priority` | nein | `high` (Hohe Priorität) oder `low` (Niedrige Priorität); ohne Angabe normal. Die App sortiert offene Einträge danach (ab Version 0.14.1, ältere Versionen übergehen das Feld) |

Einträge mit unbekanntem Status, ohne Nummer oder Titel sowie doppelte Nummern lässt die App weg.

**Bitte beim Bearbeiten:** `updated_at` auf das aktuelle Datum setzen und keine personenbezogenen
Daten oder internen Informationen eintragen. Diese Datei ist öffentlich.
