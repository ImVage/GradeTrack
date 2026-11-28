# Positivtest DAST: Cross Site Scripting

> [!WARNING]
> Der Branch `test/dast-xss` enthält absichtlich unsicheren Code und wird nie gemergt.

Der Dynamicscan erkennt ein Reflected XSS in der laufenden App und schlägt fehl. Der zweite
Positivtest mit einem anderen Lückentyp ist [SQL-Injection](dynamisch_dast-sqli_positivtest.md).

| | |
|---|---|
| Werkzeug | OWASP ZAP 2.17.0, Full Scan im Workflow [`dynamicscan.yml`](../../.github/workflows/dynamicscan.yml) |
| Lauf | [Dynamicscan #6](https://github.com/ImVage/GradeTrack/actions/runs/46164733482) vom 28.11.2026: **fehlgeschlagen** |
| Branch | [`test/dast-xss`](https://github.com/ImVage/GradeTrack/tree/test/dast-xss), Commit [`de57c5d`](https://github.com/ImVage/GradeTrack/commit/de57c5d) |
| Basis | `main` nach [PR #16](https://github.com/ImVage/GradeTrack/pull/16) (Commit `a4edf28`) |
| Gegenprobe | [Dynamicscan #8](https://github.com/ImVage/GradeTrack/actions/runs/46165142999) auf `main` (Commit `326498c`): kein Fund ab Medium |

## Eingebaute Lücke

Das Dashboard gibt den Suchtext ohne Escaping aus (`templates/dashboard.html`):

```diff
-                <span class="card-pill">Suche: {{ filters.search }}</span>
+                <span class="card-pill">Suche: {{ filters.search|safe }}</span>
```

`|safe` schaltet das Autoescaping von Jinja an dieser Stelle ab. Auf `main` steht hier die
[escapte Ausgabe](https://github.com/ImVage/GradeTrack/blob/326498c/templates/dashboard.html#L378),
aus `<` wird `&lt;`.

## Ergebnis

| Risiko | Fund | Konfidenz | Stellen |
|---|---|---|---|
| High | [Cross Site Scripting (Reflected) (40012)](https://www.zaproxy.org/docs/alerts/40012/) | Medium | 1 |

Anfrage von ZAP an die App im CI-Container:

```
Anfrage:   GET /?search=%3C%2Fspan%3E%3CscrIpt%3Ealert%281%29%3B%3C%2FscRipt%3E%3Cspan%3E&tab=modules
Parameter: search
Angriff:   </span><scrIpt>alert(1);</scRipt><span>
Beleg:     </span><scrIpt>alert(1);</scRipt><span>
```

Der Angriff steht unverändert im HTML der Antwort. Der Schritt
[*Funde ab Medium bewerten*](../../.github/workflows/dynamicscan.yml#L69) lässt den Lauf bei
jedem Fund ab Medium scheitern. Außer dem XSS meldet ZAP ab Medium nur *HTTP Only Site*, die
im Workflow begründete Ausnahme.

## Reproduzieren

*Actions → Dynamicscan → Run workflow*, Branch `test/dast-xss` wählen. Der Lauf dauert etwa
5 Minuten und endet rot mit dem Fund *Cross Site Scripting (Reflected)* in der Step Summary.
Der vollständige ZAP-Bericht hängt als Artefakt `zap-bericht` (HTML und Markdown) am Lauf.

## Grenzen

ZAP prüft, ob die Eingabe ungefiltert in der Antwort steht, und führt kein Skript im Browser
aus. Die Content Security Policy (`default-src 'self'`) würde dieses Inline-Skript in
aktuellen Browsern blockieren. Eingeschleustes HTML wie gefälschte Hinweise oder Links bliebe
trotzdem möglich. Die CSP ist deshalb nur eine zweite Schutzschicht, schützen muss das
Escaping.
