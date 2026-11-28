# Positivtest DAST: SQL-Injection

> [!WARNING]
> Der Branch `test/dast-sqli` enthält absichtlich unsicheren Code und wird nie gemergt.

Der Dynamicscan erkennt eine SQL-Injection in der laufenden App und schlägt fehl. Der zweite
Positivtest mit einem anderen Lückentyp ist [Cross Site Scripting](dynamisch_dast-xss_positivtest.md).

| | |
|---|---|
| Werkzeug | OWASP ZAP 2.17.0, Full Scan im Workflow [`dynamicscan.yml`](../../.github/workflows/dynamicscan.yml) |
| Lauf | [Dynamicscan #7](https://github.com/ImVage/GradeTrack/actions/runs/46164746775) vom 28.11.2026: **fehlgeschlagen** |
| Branch | [`test/dast-sqli`](https://github.com/ImVage/GradeTrack/tree/test/dast-sqli), Commit [`3046527`](https://github.com/ImVage/GradeTrack/commit/3046527) |
| Basis | `main` nach [PR #16](https://github.com/ImVage/GradeTrack/pull/16) (Commit `a4edf28`) |
| Gegenprobe | [Dynamicscan #8](https://github.com/ImVage/GradeTrack/actions/runs/46165142999) auf `main` (Commit `326498c`): kein Fund ab Medium |

## Eingebaute Lücke

Die Modulsuche im Dashboard setzt den Suchtext direkt in die SQL-Abfrage ein
(`gradetrack.py`):

```diff
     if search:
-        mod_query += " WHERE title LIKE ? ESCAPE '\\' OR code LIKE ? ESCAPE '\\'"
-        mod_params = [like_muster(search), like_muster(search)]
+        mod_query += f" WHERE title LIKE '%{search}%' OR code LIKE '%{search}%'"
```

Auf `main` steht hier die [parametrisierte Abfrage](https://github.com/ImVage/GradeTrack/blob/326498c/gradetrack.py#L601-L602).
Die Eingabevalidierung lässt den Suchtext durch, weil er freier Text ist (bis 50 Zeichen).
Gegen SQL-Injection schützt an dieser Stelle nur der Platzhalter `?`.

## Ergebnis

| Risiko | Fund | Konfidenz | Stellen |
|---|---|---|---|
| High | [SQL Injection (40018)](https://www.zaproxy.org/docs/alerts/40018/) | Low | 1 |

Anfrage von ZAP an die App im CI-Container:

```
Anfrage:   GET /?search=ZAP%27&tab=modules
Parameter: search
Angriff:   ZAP'
Beleg:     HTTP/1.1 500 INTERNAL SERVER ERROR
```

Das Anführungszeichen beendet den String in der Abfrage, SQLite bricht mit einem Syntaxfehler
ab und die App antwortet mit 500. Der Schritt
[*Funde ab Medium bewerten*](../../.github/workflows/dynamicscan.yml#L69) lässt den Lauf bei
jedem Fund ab Medium scheitern. Außer der SQL-Injection meldet ZAP ab Medium nur
*HTTP Only Site*, die im Workflow begründete Ausnahme.

## Reproduzieren

*Actions → Dynamicscan → Run workflow*, Branch `test/dast-sqli` wählen. Der Lauf dauert etwa
5 Minuten und endet rot mit dem Fund *SQL Injection* in der Step Summary. Der vollständige
ZAP-Bericht hängt als Artefakt `zap-bericht` (HTML und Markdown) am Lauf.

## Grenzen

ZAP schließt aus dem Serverfehler auf eine SQL-Injection und liest keine Daten aus, daher die
Konfidenz *Low*. Eine Injection, die keinen Fehler auslöst (blind SQL-Injection), kann der Scan
übersehen.

Bandit 1.9.4 meldet für Commit `3046527` keinen Fund. Die Regel B608 erkennt nur Strings, die
selbst wie eine SQL-Anweisung beginnen, hier wird aber nur `WHERE …` an die Abfrage angehängt.
Diese Lücke fällt also erst beim DAST auf. Die statische und die dynamische Prüfung ergänzen
sich, keine von beiden findet jede SQL-Injection.
