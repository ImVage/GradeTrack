# Bericht Dynamicscan (OWASP ZAP)

Bericht des letzten Dynamicscan-Laufs auf `main`. Der unveränderte Originalbericht von ZAP liegt
in [`zap-bericht.md`](zap-bericht.md).

| | |
|---|---|
| Lauf | [Dynamicscan #8](https://github.com/ImVage/GradeTrack/actions/runs/46165142999) vom 28.11.2026 |
| Stand | `main`, Commit `326498c` (nach [PR #16](https://github.com/ImVage/GradeTrack/pull/16)) |
| Ergebnis | ✅ kein Fund ab Medium, Lauf bestanden |
| Werkzeug | OWASP ZAP 2.17.0 (Docker-Image per Digest), Workflow [`dynamicscan.yml`](../../.github/workflows/dynamicscan.yml) |

Seit diesem Lauf haben sich auf `main` nur Dateien unter `docs/` geändert. App, Templates,
Dockerfile und Workflow sind unverändert, der Bericht gilt damit für den aktuellen Stand.

## Was geprüft wurde

- **Ziel:** das Docker-Image von GradeTrack, im CI-Lauf gebaut und auf `localhost:8000`
  gestartet (Demo-Daten, zufälliger `GRADETRACK_SECRET_KEY` nur für diesen Lauf)
- **Anmeldung:** als Prüfungsamt über `POST /auth/login`, ZAP sendet den Token bei jeder
  Anfrage im Header `X-API-Token`. Damit erreicht der Scan auch die geschützten Seiten.
- **Scan:** Full Scan (Spider 2 Minuten, danach aktive Angriffe wie SQL-Injection und XSS,
  höchstens 12 Minuten). ZAP hat 27 Endpunkte gefunden.
- **Bewertung:** Jeder Fund ab Medium lässt den Lauf scheitern. Ausgenommen ist nur
  *HTTP Only Site* mit Begründung im Workflow.

## Ergebnis

| Risiko | Anzahl | Funde |
|---|---|---|
| High | 0 | – |
| Medium | 1 | *HTTP Only Site* (begründete Ausnahme) |
| Low | 1 | *Cookie Slack Detector* |
| Informational | 9 | Hinweise ohne Schwachstelle, siehe unten |

### Medium: HTTP Only Site

ZAP erreicht die App nur über HTTP, nicht über HTTPS. Im Container spricht gunicorn bewusst nur
HTTP, im Betrieb terminiert ein Reverse-Proxy HTTPS davor. Das Session-Cookie ist standardmäßig
`Secure` (`GRADETRACK_SECURE_COOKIES=1`) und wird nur über HTTPS gesendet.

**Restrisiko:** Wird die App ohne Reverse-Proxy direkt im Netz betrieben, laufen Passwörter und
Tokens unverschlüsselt. Das README gibt den Port deshalb nur auf `127.0.0.1` frei.

### Low: Cookie Slack Detector

ZAP lässt das Cookie `session` bei `GET /logout` weg und bekommt dieselbe Antwort. Das ist hier
erwartet: Der Logout leert die Session und leitet immer zum Login weiter, egal ob ein Cookie
mitgeschickt wird. Außerdem meldet sich der Scan über den Header `X-API-Token` an, nicht über
das Cookie. Eine fehlende Anmeldeprüfung steckt nicht dahinter.

### Informational

| Hinweis | Bewertung |
|---|---|
| User Controllable HTML Element Attribute (Potential XSS) | `search`, `tab` und `status` erscheinen in HTML-Attributen. Jinja escapt sie, die aktiven XSS-Angriffe von ZAP blieben ohne Fund. Ohne Escaping meldet ZAP hier ein XSS (siehe [Positivtest XSS](../evidence/dynamisch_dast-xss_positivtest.md)). |
| Authentication Request Identified | ZAP hat das Login-Formular erkannt. |
| Session Management Response Identified | ZAP hat das Cookie `session` als Sitzungs-Cookie erkannt. |
| Cookie Slack Detector | wie oben, für weitere Seiten |
| Modern Web Application | Seiten nutzen JavaScript (`static/js/`). |
| Non-Storable Content, Storable and Cacheable Content, Storable but Non-Cacheable Content | Angaben zum Caching einzelner Antworten. Die Antworten mit Noten sind nur nach Anmeldung erreichbar. |
| User Agent Fuzzer | ZAP meldet abweichende Antworten bei anderen User-Agents. Die App wertet den User-Agent nicht aus, die Seiten unterscheiden sich durch das CSRF-Token, das bei jedem Aufruf neu erzeugt wird. |

### Auffälligkeit: 55 % der Antworten mit 4xx

Mehr als die Hälfte der Anfragen von ZAP hat die App mit einem 4xx-Status abgelehnt. Das ist
gewollt: Ungültige Eingaben weist die Eingabevalidierung sofort mit 400 ab (Fail Fast),
ebenso Formulare ohne gültiges CSRF-Token. Unbekannte IDs führen zu 404. Diese Angriffe
erreichen die Datenbank gar nicht erst.

## Grenzen des Scans

- ZAP findet nur, was der Spider in 2 Minuten erreicht. Die JSON-API wird mitgescannt, soweit
  sie verlinkt ist; einen eigenen API-Scan mit OpenAPI-Beschreibung gibt es nicht.
- Der Scan läuft nur als Prüfungsamt. Ob Studierende fremde Daten sehen können, prüfen die
  [Anwendungstests](../evidence/dynamisch_anwendungstests_positivtest.md), nicht ZAP.
- Der Scan läuft bei Bedarf (*Actions → Dynamicscan → Run workflow*), nicht bei jedem Pull
  Request.

Dass der Scan echte Lücken erkennt und dann scheitert, zeigen die Positivtests
[SQL-Injection](../evidence/dynamisch_dast-sqli_positivtest.md) und
[Cross Site Scripting](../evidence/dynamisch_dast-xss_positivtest.md).

## Bericht aktualisieren

Den Bericht legen wir von Hand ab, weil die Workflows nur Leserechte auf das Repository haben
und nicht selbst committen sollen. Jeder Lauf erzeugt den Bericht automatisch als Step Summary
und als Artefakt `zap-bericht` (HTML und Markdown). Nach einer Änderung an App, Templates,
Dockerfile oder Workflow:

1. *Actions → Dynamicscan → Run workflow* auf `main` starten.
2. Artefakt `zap-bericht` herunterladen, `zap-bericht.md` hier ersetzen.
3. Kopf und Bewertung in dieser Datei anpassen.
