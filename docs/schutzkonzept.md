# Schutzkonzept GradeTrack

GradeTrack verwaltet Prüfungsnoten. Studierende tragen Noten ein, das Prüfungsamt bestätigt
sie. Schützenswert sind vor allem die Integrität der Noten, Passwörter und API-Tokens sowie
die persönlichen Daten der Studierenden. Wie die App aufgebaut ist und wie man sie bedient,
steht im [README](../README.md).

Vertieft haben wir **Code Security** und **Dynamisches Testing**.

Pro Feld sind die Kriterien aus der Aufgabenstellung aufgeführt. Angehakt ist nur, was im
Repository umgesetzt und über den verlinkten Nachweis prüfbar ist.

| Feld | Erfüllt | Wichtigster Nachweis |
|---|---|---|
| 1. Building von Artefakten | 2 von 2 | [`scripts/build.sh`](../scripts/build.sh), Image wird in jedem Dynamicscan gebaut und gestartet |
| 2. Code Security (**Vertiefung**) | 3 von 3 + Vertiefung | [Datenfluss](#datenfluss), Positivtests für Bandit, gitleaks, mypy und Fail Fast |
| 3. Build & Supply Chain | 4 von 4 + Vertiefung | [`supply-chain.yml`](../.github/workflows/supply-chain.yml), [`dependabot.yml`](../.github/dependabot.yml) |
| 4. Logging & Betrieb | 3 von 3 | JSON-Logs, `/health`, [`scripts/healthcheck.py`](../scripts/healthcheck.py) |
| 5. Dynamisches Testing (**Vertiefung**) | 2 von 2 + Vertiefung | [Bericht Dynamicscan](reports/dynamicscan.md), drei Positivtests |

GradeTrack startete absichtlich unsicher (Tag `baseline-vulnerable`). Jede Prüfung haben wir
eingebaut, solange der Code noch unsicher war, und die Funde direkt im selben oder im nächsten
Pull Request behoben. Was dabei gefunden wurde, steht im jeweiligen Feld. Alle Prüfungen außer
dem DAST-Scan sind im Ruleset für `main` Pflicht-Checks: Ein Pull Request mit rotem Check lässt
sich nicht mergen, auch nicht mit Approval.

---

## 1. Building von Artefakten (mind. 1)

- [x] Das Repository beschreibt Build/Packaging in der Dokumentation.
- [x] Im Repository befindet sich ein Skript, das Build/Packaging maschinell durchführen
  kann. Die Nutzung des Skripts ist dokumentiert.
- [ ] *Vertiefung:* Ein Merge in einen Deployment-Branch baut und veröffentlicht das
  Artefakt automatisch.

**Warum das für uns wichtig ist:** Solange jeder die App bei sich selbst einrichtet, läuft sie
überall ein bisschen anders: andere Python-Version, andere Pakete, andere Einstellungen.
Fehler lassen sich dann schwer nachvollziehen, und getestet wird nicht unbedingt das, was
später läuft.

**Was wir umgesetzt haben:** GradeTrack wird als Docker-Image gebaut. Das Skript
`scripts/build.sh` erzeugt es mit einem Befehl und taggt es mit dem Commit, aus dem es stammt.
Das Image läuft als eigener Benutzer ohne Root-Rechte, enthält keine Secrets und nutzt gunicorn
statt des Flask-Entwicklungsservers.

| Kriterium | Umsetzung | Nachweis |
|---|---|---|
| Build in der Doku beschrieben | README, Abschnitt [Mit Docker bauen und starten](../README.md#mit-docker-bauen-und-starten): bauen, starten, Datenbank-Volume, Einstellungen per `.env` | Der Abschnitt selbst, die Schritte laufen in jedem Dynamicscan (siehe nächste Zeile) |
| Build-Skript, Nutzung dokumentiert | [`scripts/build.sh`](../scripts/build.sh) baut aus dem [`Dockerfile`](../Dockerfile), taggt `gradetrack:<commit>` und `gradetrack:latest`, setzt das Label `org.opencontainers.image.revision` und warnt bei uncommitteten Änderungen | Der Workflow [Dynamicscan](../.github/workflows/dynamicscan.yml) baut das Image bei jedem Lauf mit diesem Skript und startet es, z. B. [Lauf #8](https://github.com/ImVage/GradeTrack/actions/runs/46165142999) |

Die Vertiefung (automatisches Veröffentlichen in eine Registry) haben wir nicht umgesetzt.

**Ausblick:** Bisher baut jeder das Image selbst. Würde ein Workflow es bei jedem Merge auf
`main` bauen und in eine Registry legen, liefe im Betrieb genau das Image, das auch gescannt
wurde, und ein fehlerhafter Stand ließe sich per Tag sofort zurückrollen.

---

## 2. Code Security (mind. 1) – Vertiefung

- [x] Eingaben werden früh validiert und folgen dem „Fail Fast“-Prinzip. Zusätzlich nutzt
  das Repository automatisiert einen statischen Type Checker.
- [x] Die Anwendung setzt explizit sichere Defaults und behandelt mögliche Fehler explizit
  und sicher.
- [x] SAST und Secret Scanning werden automatisiert ausgeführt.
- [x] *Vertiefung:* Alle drei Punkte sind erfüllt, der Datenfluss ist dokumentiert, und für
  jedes Scan-Tool sowie für Fail Fast gibt es einen Positivtest.

**Warum das für uns wichtig ist:** Hier liegt bei GradeTrack das größte Risiko. Die App nimmt
viele Eingaben entgegen, schreibt in eine Datenbank und unterscheidet zwei Rollen. Im
Ausgangsstand (Tag `baseline-vulnerable`) stecken SQL-Injection, hartkodierte Secrets, MD5-Hashes
für Passwörter und fehlende Rechteprüfungen. Ein Student könnte so fremde Noten sehen, seine
eigenen Noten selbst bestätigen oder an die Tokens des Prüfungsamts kommen.

**Was wir umgesetzt haben:** Jede Eingabe wird am Eingang gegen ein Schema geprüft, Ungültiges
wird sofort mit 400 abgelehnt statt „repariert“. Datenbankzugriffe laufen nur noch mit
Platzhaltern. Secrets kommen aus Umgebungsvariablen, unsichere Einstellungen muss man bewusst
einschalten, und Fehler erreichen den Nutzer nie mit internen Details. Bandit, gitleaks und
mypy laufen vor jedem Commit und noch einmal in der CI.

### Datenfluss

Das Diagramm zeigt den Weg einer Anfrage durch die App, die beiden Vertrauensgrenzen und an
welcher Stelle welche Prüfung greift. Jede Station kann die Anfrage ablehnen, bevor etwas die
Datenbank erreicht.

![Datenfluss in GradeTrack](img/06_datenfluss.excalidraw.svg)

### Umsetzung und Nachweise

| Kriterium | Umsetzung | Nachweis |
|---|---|---|
| Fail Fast | Pydantic-Modelle in [`schemas.py`](../schemas.py) mit Wertebereichen für Note, ECTS, Semester, Versuch und IDs, unbekannte Felder werden abgelehnt (`extra="forbid"`). JSON wird im Strict-Modus geprüft, Formular- und URL-Parameter (immer Text) gegen dieselben Grenzen. Die Prüfung läuft vor jedem Datenbankzugriff, Fehler gehen als 400 mit Feldangabe zurück. | [Positivtest Fail Fast](evidence/code-security_failfast_positivtest.txt): 16 von 16 Tests am alten Code rot (Eingaben gespeichert oder 500), [`tests/test_fail_fast.py`](../tests/test_fail_fast.py) |
| Type Checker | mypy im Modus `strict` mit Pydantic-Plugin für `gradetrack.py`, `schemas.py` und `scripts/healthcheck.py` ([`pyproject.toml`](../pyproject.toml)), Job *Type Checker (mypy)* in [`code-security.yml`](../.github/workflows/code-security.yml) und pre-commit | [Positivtest mypy](evidence/code-security_mypy_positivtest.txt): 81 Fehler am alten Code |
| Sichere Defaults | Ohne `GRADETRACK_SECRET_KEY` (mind. 32 Zeichen) startet die App nicht. Demo-Benutzer nur mit `GRADETRACK_DEMO_DATA=1`, Session-Cookie `Secure`, `HttpOnly` und `SameSite=Lax`, Debug aus, Entwicklungsserver nur auf `127.0.0.1`. Passwörter mit scrypt, API-Tokens zufällig und nur als SHA-256-Hash gespeichert. CSRF-Schutz für alle Formulare, Security-Header (CSP `default-src 'self'`, `frame-ancestors 'none'`). Container ohne Root-Rechte. | [`gradetrack.py`](../gradetrack.py), [`Dockerfile`](../Dockerfile), Einstellungen im [README](../README.md#schnellstart) |
| Sichere Fehlerbehandlung | Ein zentraler Fehlerhandler antwortet bei unerwarteten Fehlern nur mit `{"error": "Interner Fehler", "error_id": "…"}`. Stacktrace und Pfad gehen mit derselben ID ins Log. Bekannte Fehlerfälle (doppelter Benutzername, unbekannte ID, zu große Zahl) werden gezielt behandelt statt als 500. | [Bericht Dynamicscan](reports/dynamicscan.md): kein Fund zu Fehlermeldungen oder Informationslecks |
| SAST | Bandit über den Anwendungscode, Job *SAST (Bandit)* und pre-commit | [Positivtest Bandit](evidence/code-security_bandit_positivtest.txt): 6 Funde am alten Code (u. a. MD5, `random` für Tokens, SQL per String) |
| Secret Scanning | gitleaks über die **gesamte Git-History**, Standardregeln plus zwei eigene Regeln in [`.gitleaks.toml`](../.gitleaks.toml) für GradeTrack-Tokens (`gt_…`) und fest eingetragene `SECRET_KEY`. Job *Secret Scanning (gitleaks)* und pre-commit | [Positivtest gitleaks](evidence/code-security_gitleaks_positivtest.txt): beide Secrets im Ausgangscommit gefunden |
| Datenfluss | Diagramm oben, Quelle als Excalidraw-Szene in der SVG | [`docs/img/06_datenfluss.excalidraw.svg`](img/06_datenfluss.excalidraw.svg) |

Die Positivtests sind die ersten Läufe beim Einbau in PR #13: Alle vier Prüfungen schlugen am
damaligen Code an. Die Fixes kamen mit PR #14 in denselben Branch, erst danach wurde #13 nach
`main` gemergt. Die Prüfungen kamen also zusammen mit den Fixes auf `main`, ein roter Check war
dort nie.

### Werkzeuge und Entscheidungen

- **Pydantic statt eigener Prüffunktionen:** Ein Schema pro Eingabe ist kürzer als verstreute
  `if`-Abfragen und lässt sich mit mypy prüfen. Für JSON gilt der Strict-Modus: `"5"` wird
  nicht still zur Zahl 5. Unbekannte Felder werden immer abgelehnt.
- **Bandit:** prüft Python-Code ohne Konto oder Server und läuft lokal und in der CI mit
  derselben gepinnten Version aus `requirements-dev.txt`.
- **gitleaks über die ganze History:** Ein Secret, das einmal committet wurde, bleibt in der
  History, auch wenn es im aktuellen Code fehlt. Die zwei Secrets aus dem Ausgangscommit sind
  per Fingerprint in [`.gitleaksignore`](../.gitleaksignore) ausgenommen, gelten als
  kompromittiert und werden nicht mehr verwendet. Neue Funde schlagen weiter an. Die History
  schreiben wir nicht um, weil der Tag `baseline-vulnerable` den Ausgangsstand belegen soll.
- **pre-commit und CI:** Die Hooks geben schnelle Rückmeldung, lassen sich aber mit
  `git commit --no-verify` umgehen. Deshalb laufen dieselben Prüfungen in der CI noch einmal und
  sind dort Pflicht-Checks.

### Bewertung

**Umgehbarkeit:** Lokal ist alles umgehbar, auf `main` nicht. Ohne grüne Checks und ein Review
kommt kein Code nach `main`. Die Workflows haben nur Leserechte (`contents: read`), die Actions
sind per Commit-SHA gepinnt.

**False Negatives:** Bandit erkennt keine SQL-Injection, wenn die Abfrage per `+=`
zusammengesetzt wird. Das haben wir zweimal gesehen: im alten Code bei `GET /grades` und im
[DAST-Positivtest SQL-Injection](evidence/dynamisch_dast-sqli_positivtest.md), wo erst ZAP die
Lücke findet. gitleaks hätte die Secrets im Ausgangsstand mit den Standardregeln nicht
gefunden, erst die eigenen Regeln erkennen sie.

**False Positives:** Bandit meldet Demo-Passwörter in den Tests. `tests/` ist deshalb für
Bandit und gitleaks ausgenommen. Der Preis: Ein echtes Secret in `tests/` würde nicht gemeldet.

**Erweiterbarkeit:** Ein neuer Endpunkt ist nur geschützt, wenn er ein Schema über
`json_eingabe` bzw. `parameter_eingabe` nutzt. Das erzwingt kein Werkzeug, es bleibt Aufgabe
des Reviews.

| Mitigiertes Risiko | Verbleibendes Risiko |
|---|---|
| SQL-Injection: nur Abfragen mit Platzhaltern, Sortierung über eine feste Liste | Neue Abfragen per String rutschen an Bandit vorbei, wenn sie nicht wie ein SQL-Befehl beginnen |
| Ungültige oder manipulierte Eingaben erreichen die Datenbank nicht | Neue Endpunkte ohne Schema sind nicht automatisch abgedeckt |
| Passwort- und Token-Diebstahl aus der Datenbank: scrypt und SHA-256-Hashes | Kein Rate Limiting beim Login, Raten von Passwörtern bremst nur scrypt |
| Fest eingetragene Secrets fallen vor dem Commit und in der CI auf | Secrets in `tests/` werden nicht erkannt |
| Interne Fehlerdetails gelangen nicht zum Nutzer | Die App selbst spricht nur HTTP, HTTPS muss ein Reverse-Proxy übernehmen |
| Typfehler fallen vor dem Merge auf | Flask-WTF liefert keine Typinformationen und ist für mypy ausgenommen |

**Ausblick:** Die größte Lücke ist, dass Bandit zusammengesetzte SQL-Abfragen übersieht.
Semgrep oder CodeQL verfolgen, ob Benutzereingaben in eine Abfrage fließen, und können so auch
diese Fehlerklasse erkennen. Beim Login kann ein Angreifer heute beliebig oft raten, ein
Limit pro IP und Benutzer (z. B. mit Flask-Limiter) würde das unterbinden.

---

## 3. Build & Supply Chain (mind. 2)

- [x] *(Immer Pflicht)* Genutzte Software-Versionen werden mit Release-Tag und Prüfsumme
  oder Commit-Hash referenziert.
- [x] Eine SBOM wird automatisiert erzeugt und ist im oder über das Repository vorzeigbar.
- [x] Abhängigkeiten werden auf bekannte Sicherheitslücken geprüft.
- [x] Ein Werkzeug unterstützt on-demand den automatisierten Update-Prozess von
  Abhängigkeiten.
- [x] *Vertiefung:* Alle Punkte sind erfüllt, und die Doku verweist auf die Nachweise.

**Warum das für uns wichtig ist:** GradeTrack besteht nicht nur aus unserem Code, sondern
auch aus fremden Paketen wie Flask, Werkzeug und Pydantic. Wird eines davon manipuliert oder
hat es eine bekannte Lücke, betrifft uns das direkt, ohne dass wir selbst einen Fehler
gemacht haben. Ohne feste Versionen weiß außerdem niemand genau, was installiert ist.

**Was wir umgesetzt haben:** Alle Python-Pakete stehen mit exakter Version und SHA-256-Prüfsumme
im Lock-File und werden nur mit Hash-Prüfung installiert. Base-Images (auch für ZAP und
gitleaks) sind per Digest gepinnt, GitHub Actions und pre-commit-Hooks per Commit-SHA. Die CI
prüft die Abhängigkeiten auf bekannte Lücken und erzeugt eine SBOM. Dependabot schlägt
wöchentlich Updates vor.

| Kriterium | Umsetzung | Nachweis |
|---|---|---|
| Versionen mit Prüfsumme/Commit-Hash | `requirements.txt` und `requirements-dev.txt` mit SHA-256, Installation mit `--require-hashes`; Actions und Hooks per Commit-SHA, Release-Tag im Schrittnamen bzw. Kommentar; Images per Digest; [`scripts/check-pinning.sh`](../scripts/check-pinning.sh) erzwingt das in der CI | [Positivtest Pinning](evidence/supply-chain_pinning_positivtest.txt) |
| Prüfung auf bekannte Lücken | `pip-audit` im Workflow [`supply-chain.yml`](../.github/workflows/supply-chain.yml), bei Push/PR auf `main`, wöchentlich und manuell; ein Fund lässt den Lauf fehlschlagen | [Lauf auf `main`](evidence/supply-chain_pip-audit_main.txt), [Positivtest](evidence/supply-chain_pip-audit_positivtest.txt): 23 bekannte Lücken in veralteten Versionen von Jinja2 und Werkzeug |
| SBOM automatisiert erzeugt | `cyclonedx-py` erzeugt im selben Workflow eine validierte CycloneDX-SBOM und lädt sie als Artefakt `sbom` hoch | Artefakt `sbom` am letzten Lauf unter *Actions → Supply Chain*, [Kopie im Repository](evidence/sbom.cdx.json) (Stand nach PR #20, identisch mit der CI-Ausgabe) |
| Automatisierte Updates | Dependabot für pip, GitHub Actions und Docker, wöchentlich, pip- und Actions-Updates je in einem gruppierten PR, Präfix `build(deps)` bzw. `ci(deps)` ([`dependabot.yml`](../.github/dependabot.yml)). Jeder Dependabot-PR durchläuft alle Pflicht-Checks. | [PR #8](https://github.com/ImVage/GradeTrack/pull/8): Update auf Python 3.15 vorgeschlagen, von uns begründet abgelehnt, weil Lock-File und CI auf 3.14 abgestimmt sind |

Beim Einbau fand pip-audit in unseren Versionen keine bekannte Lücke. Dass es anschlägt, zeigt
der Positivtest mit absichtlich veralteten Versionen. Dependabot schlug als Erstes Python 3.15
vor (PR #8), das haben wir bewusst nicht übernommen.

Die Kopie der SBOM im Repository zeigt den Stand eines Commits. Die jeweils aktuelle SBOM hängt
am letzten Lauf von *Supply Chain*.

---

## 4. Logging & Betrieb (mind. 1)

- [x] Die Anwendung schreibt strukturierte, maschinenlesbare Logs in STDOUT oder eine Datei.
- [x] Für die Hauptanwendung ist ein sinnvoller Health Check konfiguriert.
- [x] Ein separates Health-Check-Skript unterscheidet HEALTHY und UNHEALTHY.
- [ ] *Vertiefung:* Logs werden ausgewertet, um Verfügbarkeit und Fehlerquote zu ermitteln.

**Warum das für uns wichtig ist:** Im Ausgangsstand gibt GradeTrack nur unstrukturierte
`print`-Meldungen aus, und darin stehen sogar Klartext-Passwörter und Tokens. Gleichzeitig
meldet `/health` immer „ok“, auch wenn die Datenbank gar nicht erreichbar ist. Ob die App
wirklich funktioniert und wer wann was geändert hat, lässt sich so nicht nachvollziehen.

**Was wir umgesetzt haben:** Die App schreibt jedes Ereignis als JSON-Zeile nach STDOUT, ohne
Passwörter, Tokens oder Query-Strings. Der Health Check prüft die Datenbank, Docker nutzt ihn,
und ein eigenes Skript prüft die App von außen.

| Kriterium | Umsetzung | Nachweis |
|---|---|---|
| Strukturierte Logs | `JsonFormat` und `protokolliere()` in [`gradetrack.py`](../gradetrack.py): jede Anfrage (`request` mit Methode, Pfad, Status, Benutzer-ID) und Fachereignisse wie `login_failed`, `grade_created`, `grade_approved`, `user_created`, `health_failed`, `internal_error`. Pfad ohne Query-String, kein gunicorn-Zugriffslog. | Beispiel unten |
| Health Check der Hauptanwendung | `GET /health` öffnet die Datenbank schreibgeschützt und prüft, ob die Tabellen `users`, `modules` und `grades` vorhanden sind. Gesund: `200`, gestört: `503` ohne interne Details, der Grund steht als `health_failed` im Log. Der `HEALTHCHECK` im [`Dockerfile`](../Dockerfile) ruft den Endpunkt alle 30 s auf, nach 3 Fehlschlägen ist der Container `unhealthy`. | [`tests/test_health.py`](../tests/test_health.py) (fehlende Datenbank, fehlende Tabelle), Workflow *Dynamictest* |
| Separates Health-Check-Skript | [`scripts/healthcheck.py`](../scripts/healthcheck.py) ruft `/health` von außen auf und meldet `HEALTHY` (Exit-Code 0) oder `UNHEALTHY` mit Grund (Exit-Code 1): nicht erreichbar, Zeitüberschreitung, `503` oder zu langsam. Nur Standardbibliothek, damit es auch ohne venv in Cron oder Monitoring läuft. Nutzung und Behebung im [README](../README.md#health-check-skript). | [`tests/test_healthcheck_skript.py`](../tests/test_healthcheck_skript.py), [Positivtest](evidence/betrieb_healthcheck_positivtest.txt) |

Log eines fehlgeschlagenen und eines erfolgreichen Logins, einer ungültigen Note und einer
Bestätigung (lokaler Lauf):

```json
{"time": "2026-11-28T19:15:39.268+00:00", "level": "WARNING", "event": "login_failed", "username": "pamt"}
{"time": "2026-11-28T19:15:39.268+00:00", "level": "INFO", "event": "request", "method": "POST", "path": "/auth/login", "status": 401, "user_id": null}
{"time": "2026-11-28T19:15:39.313+00:00", "level": "INFO", "event": "login_ok", "user_id": 1}
{"time": "2026-11-28T19:15:39.315+00:00", "level": "INFO", "event": "request", "method": "POST", "path": "/grades", "status": 400, "user_id": 1}
{"time": "2026-11-28T19:15:39.316+00:00", "level": "INFO", "event": "grade_approved", "user_id": 1, "grade_id": 3}
```

**Ausblick:** Die Logs werden geschrieben, aber noch von niemandem ausgewertet. Häufen sich
`login_failed` für einen Benutzer oder steigt der Anteil an `internal_error`, fällt das heute
nicht auf. Weil jede Zeile JSON ist, reicht dafür schon ein kleines Skript oder ein Alarm im
Log-System.

---

## 5. Dynamisches Testing (mind. 1) – Vertiefung

- [x] Automatisierte Anwendungstests prüfen korrekte Funktionalität bei Codeänderungen und
  scheitern nachweislich bei einer fehlerhaften Änderung.
- [x] DAST kann bei Bedarf automatisiert ausgeführt werden. Zwei Positivtests zeigen, dass
  zwei verschiedenartige Probleme mit Schweregrad mindestens medium erkannt werden.
- [x] *Vertiefung:* Beide Punkte sind erfüllt, und im Repository liegt ein lesbarer Bericht
  des letzten Test- bzw. DAST-Laufs.

**Warum das für uns wichtig ist:** Manche Fehler sieht man erst, wenn die App läuft, etwa ob
ein Student wirklich keine fremden Noten bestätigen kann oder ob eine Suchanfrage die
Datenbank manipuliert. Außerdem haben wir für Code Security viel am Code geändert. Ohne Tests
merken wir nicht, wenn dabei etwas kaputtgeht.

**Was wir umgesetzt haben:** pytest-Tests laufen bei jedem Pull Request und blockieren den
Merge, wenn einer fehlschlägt. Ein Full Scan mit OWASP ZAP greift die laufende App bei Bedarf
an und scheitert bei jedem Fund ab Medium.

| Kriterium | Umsetzung | Nachweis |
|---|---|---|
| Anwendungstests | pytest, Workflow [`dynamictest.yml`](../.github/workflows/dynamictest.yml), Job *Anwendungstests* (Pflicht-Check). Jeder Test bekommt eine eigene Datenbank. Geprüft werden Anmeldung, Rollen, Noten, Oberfläche, Fail Fast und Health Check. | Ergebnis als Tabelle in der Step Summary, JUnit-Bericht als Artefakt `test-report` |
| Tests scheitern bei fehlerhafter Änderung | Rollenprüfung beim Bestätigen entfernt, Test `test_student_darf_note_nicht_bestaetigen` schlägt fehl, Merge trotz Approval gesperrt | [Positivtest Anwendungstests](evidence/dynamisch_anwendungstests_positivtest.md) ([PR #10](https://github.com/ImVage/GradeTrack/pull/10)) |
| DAST bei Bedarf | ZAP 2.17.0 Full Scan im Workflow [`dynamicscan.yml`](../.github/workflows/dynamicscan.yml) (*Run workflow*): baut das Image, startet es, meldet sich per Token als Prüfungsamt an, scheitert ab Medium | [Lauf #8 auf `main`](https://github.com/ImVage/GradeTrack/actions/runs/46165142999) |
| Zwei verschiedenartige Positivtests | SQL-Injection (Datenbank) und Reflected XSS (Ausgabe im Browser), je auf einem eigenen Branch eingebaut, beide High | [Positivtest SQL-Injection](evidence/dynamisch_dast-sqli_positivtest.md), [Positivtest XSS](evidence/dynamisch_dast-xss_positivtest.md) |
| Lesbarer Bericht im Repository | Bewertete Zusammenfassung auf Deutsch und unveränderter ZAP-Bericht | [`docs/reports/dynamicscan.md`](reports/dynamicscan.md), [`docs/reports/zap-bericht.md`](reports/zap-bericht.md) |

### Was der Scan gefunden hat

Der erste Lauf direkt nach dem Einbau (PR #11) scheiterte mit sieben Fundarten:
SQL-Injection, Reflected und Persistent XSS (High) sowie fehlende CSRF-Tokens, CSP,
Clickjacking-Schutz und Subresource Integrity (Medium). Alle sieben haben wir in PR #12
behoben, der Scan auf dem Branch war danach grün.

Weil der Scan kein Pflicht-Check ist, kam ein Fehler trotzdem bis auf `main`: Nach den
Änderungen für Code Security führten sehr große IDs zu einem Serverfehler, weil SQLite sie
nicht speichern kann. ZAP fand das beim nächsten Lauf, behoben in
[PR #16](https://github.com/ImVage/GradeTrack/pull/16). Seitdem ist der Scan auf `main` grün.

### Werkzeuge und Entscheidungen

- **Full Scan statt Baseline:** Der Baseline-Scan greift nicht aktiv an und hätte weder
  SQL-Injection noch XSS gefunden.
- **Nur bei Bedarf, nicht bei jedem Pull Request:** Ein Lauf dauert etwa 5 Minuten. Die
  schnellen Anwendungstests laufen bei jedem PR, der Scan vor Abgaben und nach größeren
  Änderungen.
- **Eigene Bewertung statt Exit-Code von ZAP:** Ein Python-Schritt liest den JSON-Bericht und
  lässt den Lauf ab Medium scheitern. Die einzige Ausnahme, *HTTP Only Site*, steht mit
  Begründung im Workflow und in jeder Step Summary.
- **Bericht von Hand abgelegt:** Die Workflows haben nur Leserechte und sollen nicht selbst
  committen. Jeder Lauf erzeugt den Bericht automatisch als Artefakt, den letzten Stand von
  `main` legen wir in `docs/reports/` ab.
- **Positivtests auf eigenen Branches:** Die unsicheren Änderungen liegen nur auf
  `test/dast-sqli`, `test/dast-xss` und `test/positivtest-rollenpruefung`, nie auf `main`.
  Jeder Branch enthält genau eine Lücke, dadurch ist eindeutig, was der Fund belegt.

### Bewertung

**Umgehbarkeit:** Die Anwendungstests sind Pflicht-Check, der Positivtest zeigt, dass der Merge
dann auch mit Approval gesperrt ist. Der DAST-Scan ist nicht Pflicht und muss bewusst gestartet
werden.

**False Negatives:** Tests finden nur, wofür es einen Test gibt. Die Rollentests decken die
API-Aktionen des Prüfungsamts ab, nicht dieselben Aktionen in der Weboberfläche. ZAP erkennt
SQL-Injection nur über den Serverfehler (Konfidenz *Low*), eine Injection ohne Fehler kann
durchrutschen.

**False Positives:** Im letzten Lauf keine. *HTTP Only Site* ist für den Scan im Container
erwartbar und deshalb ausgenommen.

| Mitigiertes Risiko | Verbleibendes Risiko |
|---|---|
| Fehlerhafte Rechteprüfung an der API kommt nicht nach `main` | Rechteprüfung der Weboberfläche ohne eigenen Test |
| SQL-Injection und XSS in der laufenden App werden erkannt | Blind SQL-Injection und Lücken, die der Spider in 2 Minuten nicht erreicht |
| Fehler bei unerwarteten Eingaben (z. B. Integer Overflow) fallen auf | Der Scan läuft nur als Prüfungsamt, Zugriffe als Student prüfen nur die Tests |
| Regressionen nach Änderungen fallen vor dem Merge auf | Der Scan läuft nicht automatisch bei jedem PR |

**Ausblick:** Naheliegend sind Rollentests für die Weboberfläche (`/ui/grades/<id>/approve`,
`/ui/grades/<id>/delete`, `/ui/users/add`). Die Rechteprüfung ist dort im Code vorhanden, aber
kein Test würde merken, wenn sie wegfällt. Außerdem kennt ZAP nur die Endpunkte, die der Spider findet. Mit einer
OpenAPI-Beschreibung würde er alle JSON-Endpunkte gezielt angreifen.

---

## Warum diese zwei Vertiefungen

Code Security und Dynamisches Testing ergänzen sich. Code Security findet Schwachstellen im
Quellcode, bevor die App läuft. Dynamisches Testing greift die laufende App an und zeigt, was
von außen tatsächlich ausnutzbar ist. Dass beides nötig ist, hat sich in diesem Projekt gezeigt:
Bandit übersieht die SQL-Injection auf `test/dast-sqli`, ZAP findet sie. Umgekehrt erkennt ZAP
keine hartkodierten Secrets, gitleaks schon.
