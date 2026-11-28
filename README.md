# GradeTrack

**Notenverwaltung für Studierende und Prüfungsamt: Flask-Web-App mit REST-API**

[![Supply Chain](https://github.com/ImVage/GradeTrack/actions/workflows/supply-chain.yml/badge.svg?branch=main)](https://github.com/ImVage/GradeTrack/actions/workflows/supply-chain.yml)
[![Code Security](https://github.com/ImVage/GradeTrack/actions/workflows/code-security.yml/badge.svg?branch=main)](https://github.com/ImVage/GradeTrack/actions/workflows/code-security.yml)
[![Dynamictest](https://github.com/ImVage/GradeTrack/actions/workflows/dynamictest.yml/badge.svg?branch=main)](https://github.com/ImVage/GradeTrack/actions/workflows/dynamictest.yml)
[![Dynamicscan](https://github.com/ImVage/GradeTrack/actions/workflows/dynamicscan.yml/badge.svg?branch=main)](https://github.com/ImVage/GradeTrack/actions/workflows/dynamicscan.yml)
![Python 3.14](https://img.shields.io/badge/python-3.14-3776AB?logo=python&logoColor=white)
![Docker](https://img.shields.io/badge/container-docker-2496ED?logo=docker&logoColor=white)
[![pre-commit](https://img.shields.io/badge/pre--commit-enabled-FAB040?logo=pre-commit&logoColor=white)](.pre-commit-config.yaml)
[![Dependabot](https://img.shields.io/badge/dependabot-enabled-025E8C?logo=dependabot&logoColor=white)](.github/dependabot.yml)

GradeTrack ist das Basisprogramm unserer Prüfungsleistung im Modul *Security by Design*. Studierende tragen ihre Prüfungsnoten ein, das Prüfungsamt bestätigt sie
offiziell. An dieser App zeigen wir, wie Build, Tests, Betrieb und weitere
DevSecOps-Maßnahmen sinnvoll eingerichtet und begründet werden.

**Team:** Tobias Gehrke, Pavel Kullmann, Anastasia Rotermel

> [!IMPORTANT]
> **Vertiefungen:** Code Security und Dynamisches Testing. Kriterien, Umsetzung, Nachweise und
> Restrisiken aller fünf Felder stehen im [Schutzkonzept](docs/schutzkonzept.md).

> [!WARNING]
> Die Ausgangsversion (Tag `baseline-vulnerable`, Branch `vulnerable`) und die Positivtest-Branches
> `test/…` enthalten **absichtlich Schwachstellen** und werden nie gemergt. Abgesichert ist
> nur `main`.

## Inhalt

- [Was die App macht](#was-die-app-macht)
- [Rollen](#rollen)
- [Aufbau](#aufbau)
- [Seiten und Endpunkte](#seiten-und-endpunkte)
- [Sicherheit](#sicherheit)
- [Schnellstart](#schnellstart)
- [Projektstruktur](#projektstruktur)

---

## Was die App macht

- **Studierende** melden sich an, tragen Prüfungsleistungen ein (Modul, Note, ECTS, Semester,
  Datum, Versuch, Kommentar) und sehen ihre Übersicht: ECTS-gewichteter Notenschnitt,
  bestandene und offene Prüfungen, ECTS pro Semester.
- **Das Prüfungsamt** bestätigt oder löscht eingetragene Noten und legt neue Benutzer an.
  Jeder Benutzer erhält dabei automatisch einen API-Token.
- **Module** lassen sich im Katalog suchen, neue Module legt das Prüfungsamt an.
- Bedient wird GradeTrack über die **Weboberfläche** oder per **JSON-API**. Die Anmeldung
  läuft über eine Session (Login-Formular) oder über einen API-Token im Header `X-API-Token`.

**Schützenswert** sind vor allem:
- die **Integrität der Noten**: nur das Prüfungsamt darf sie bestätigen,
- **Passwörter und API-Tokens**,
- die **personenbezogenen Daten** der Studierenden.


## Rollen

| Rolle | Darf |
|---|---|
| `student` (Studierende/r) | eigene Noten eintragen und einsehen, Module suchen |
| `registrar` (Prüfungsamt) | alles wie `student`, zusätzlich Noten aller Studierenden sehen, bestätigen und löschen sowie Module und Benutzer anlegen |

![Rollen und Rechte](docs/img/02_rollen.excalidraw.svg)

### Lebenszyklus einer Note

Eine Note ist nach dem Eintragen **`pending`** und wird erst durch die Bestätigung des
Prüfungsamts **`approved`**.

![Lebenszyklus einer Note](docs/img/03_lebenszyklus.excalidraw.svg)

## Aufbau

Jede Anfrage durchläuft zwei Prüfungen: **Wer bist du?** (Authentifizierung) und
**Was darfst du?** (Rolle). Erst danach greift die App auf die SQLite-Datenbank zu.

![Aufbau von GradeTrack](docs/img/01_aufbau.excalidraw.svg)

Welche Prüfung an welcher Stelle greift und wo die Vertrauensgrenzen liegen, zeigt das
[Datenflussdiagramm](docs/img/06_datenfluss.excalidraw.svg) im Schutzkonzept.

## Seiten und Endpunkte

Die Farben zeigen, wer zugreifen darf: **grün** öffentlich, **blau** jede angemeldete
Rolle, **rot** nur das Prüfungsamt.

### Weboberfläche

![Weboberfläche](docs/img/04_weboberflaeche.excalidraw.svg)

### REST-API (JSON)

![REST-API](docs/img/05_rest_api.excalidraw.svg)

<details>
<summary><b>Alle Endpunkte als Tabelle</b></summary>

#### Weboberfläche

| Methode | Pfad | Zweck | Zugriff |
|---|---|---|---|
| GET, POST | `/login` | Anmeldung | öffentlich |
| GET | `/logout` | Abmeldung | angemeldet |
| GET | `/` | Dashboard; Filter `semester`, `status`, `student_id`, `search`, `tab` | angemeldet |
| POST | `/ui/grades/add` | Note eintragen | angemeldet |
| POST | `/ui/modules/add` | Modul anlegen | Prüfungsamt |
| POST | `/ui/grades/{id}/approve` | Note bestätigen | Prüfungsamt |
| POST | `/ui/grades/{id}/delete` | Note löschen | Prüfungsamt |
| POST | `/ui/users/add` | Benutzer anlegen | Prüfungsamt |

#### REST-API (JSON)

| Methode | Pfad | Zweck | Zugriff |
|---|---|---|---|
| GET | `/health` | Statusprüfung inkl. Datenbank (`200` ok, `503` gestört) | öffentlich |
| POST | `/auth/login`, `/auth/logout` | An- und Abmeldung, liefert API-Token | öffentlich |
| GET | `/modules` | Module suchen (`search`) | öffentlich |
| POST | `/modules` | Modul anlegen | Prüfungsamt |
| GET | `/grades` | Noten auflisten (`semester`, `student_id`, `status`, `sort`) | angemeldet |
| POST | `/grades` | Note anlegen | angemeldet |
| GET, PUT | `/grades/{id}` | Note lesen, ändern | angemeldet |
| GET | `/stats/ects` | Notenschnitt und ECTS (`student_id`, `semester`) | angemeldet |
| GET | `/users` | Benutzer auflisten | angemeldet |
| POST | `/grades/{id}/approve` | Note bestätigen | Prüfungsamt |
| DELETE | `/grades/{id}` | Note löschen | Prüfungsamt |
| POST | `/users` | Benutzer anlegen | Prüfungsamt |

</details>

## Sicherheit

GradeTrack startete absichtlich unsicher (Tag `baseline-vulnerable`). Jede Prüfung haben wir
eingebaut, solange der Code noch unsicher war, und die Funde direkt behoben. Heute laufen auf
`main` diese Prüfungen:

| Prüfung | Werkzeuge | Wann |
|---|---|---|
| [Supply Chain](#supply-chain-prüfen) | `check-pinning.sh`, pip-audit, cyclonedx-py | jeder Pull Request, wöchentlich |
| [Code Security](#code-security-prüfen) | Bandit, gitleaks, mypy | jeder Pull Request und vor jedem Commit |
| [Anwendungstests](#tests-ausführen) | pytest | jeder Pull Request |
| [Dynamicscan](#dynamicscan-dast) | OWASP ZAP | bei Bedarf |
| [Updates](#automatische-updates-dependabot) | Dependabot | wöchentlich |

Änderungen kommen nur per Pull Request mit Review nach `main`. Alle Prüfungen außer dem
Dynamicscan sind dort Pflicht-Checks. Was jede Prüfung bei uns gefunden hat, welche Risiken bleiben und wo die Nachweise liegen, steht im
[Schutzkonzept](docs/schutzkonzept.md).

---

## Schnellstart

**Voraussetzungen:** Python 3.14 und Git (oder nur Docker, siehe
[Mit Docker bauen und starten](#mit-docker-bauen-und-starten))

**Windows (Git Bash)**
```bash
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --require-hashes -r requirements.txt
export GRADETRACK_SECRET_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(32))')"
export GRADETRACK_DEMO_DATA=1 GRADETRACK_SECURE_COOKIES=0
python gradetrack.py
```

**Linux / macOS**
```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --require-hashes -r requirements.txt
export GRADETRACK_SECRET_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(32))')"
export GRADETRACK_DEMO_DATA=1 GRADETRACK_SECURE_COOKIES=0
python gradetrack.py
```

Die App läuft dann auf **http://localhost:5000**. Beim ersten Start wird die Datenbank
`grades.db` automatisch angelegt. Mit `python gradetrack.py --init-db` setzt ihr sie zurück.

**Einstellungen** (siehe [`.env.example`](.env.example)):

| Variable | Bedeutung | Standard |
|---|---|---|
| `GRADETRACK_SECRET_KEY` | Schlüssel für Session-Cookies, mind. 32 Zeichen. **Ohne ihn startet die App nicht.** | – |
| `GRADETRACK_DEMO_DATA` | `1` legt Beispielbenutzer und -noten mit bekannten Passwörtern an (nur Demo und Tests) | `0` |
| `GRADETRACK_SECURE_COOKIES` | `1` sendet das Session-Cookie nur über HTTPS. Für lokale Tests über `http://` auf `0` | `1` |
| `GRADETRACK_HOST`, `GRADETRACK_PORT`, `GRADETRACK_DEBUG` | Nur für den Entwicklungsserver | `127.0.0.1`, `5000`, `0` |

Ohne Beispieldaten legt ihr einen Zugang für das Prüfungsamt so an (das Passwort wird
verdeckt abgefragt): `python gradetrack.py --create-registrar <name>`

### API ausprobieren

```bash
# Anmelden: die Antwort enthält "api_token"
curl -X POST http://localhost:5000/auth/login \
     -H "Content-Type: application/json" \
     -d '{"username": "<benutzer>", "password": "<passwort>"}'

# Noten mit dem Token abrufen
curl http://localhost:5000/grades -H "X-API-Token: <token>"
```

### Mit Docker bauen und starten

GradeTrack wird als Docker-Image ausgeliefert. So laufen Tests und Betrieb überall mit
derselben Python-Version und denselben Paketen.

**Bauen** (braucht Docker und Git):

```bash
bash scripts/build.sh
```

Das Skript baut das Image aus dem [`Dockerfile`](Dockerfile) und taggt es als
`gradetrack:<commit>` und `gradetrack:latest`. Der Commit steht zusätzlich als Label
`org.opencontainers.image.revision` im Image, so lässt sich jedes Image einem Stand zuordnen.
Mit `IMAGE=<name> bash scripts/build.sh` wählt ihr einen anderen Image-Namen.

**Starten:**

```bash
cp .env.example .env        # einmalig, Werte eintragen
docker run --rm -p 127.0.0.1:8000:8000 \
    --env-file .env \
    -v gradetrack-data:/data \
    gradetrack:latest
```

Die App läuft dann auf **http://localhost:8000**. Die Datenbank liegt im Volume
`gradetrack-data` und bleibt bei einem Neustart erhalten. Zurücksetzen:
`docker volume rm gradetrack-data`. Für die Demo mit Beispielbenutzern in `.env`
`GRADETRACK_DEMO_DATA=1` setzen. Weil die App im Container nur per HTTP erreichbar ist,
für lokale Tests im Browser außerdem `GRADETRACK_SECURE_COOKIES=0` (im Betrieb terminiert
ein Reverse-Proxy HTTPS).

**Was das Image absichert:**

- **Feste Basis:** `python:3.14-slim` ist per Digest gepinnt, die Pakete werden nur aus dem
  Lock-File und mit `--require-hashes` installiert.
- **Kein root:** Die App läuft als Benutzer `gradetrack` (UID 10001). Der Code gehört root
  und ist für die App nur lesbar, beschreibbar ist nur `/data`.
- **Produktionsserver:** `gunicorn` statt des Flask-Entwicklungsservers, damit ist auch der
  Debug-Modus im Container aus.
- **Keine Secrets im Image:** `.env`, Datenbank, `.git`, Tests und Doku schließt
  [`.dockerignore`](.dockerignore) aus. Einstellungen kommen erst beim Start per `--env-file`.
- **Nur lokal erreichbar:** `-p 127.0.0.1:8000:8000` gibt den Port nur auf dem eigenen
  Rechner frei, nicht im ganzen Netz.

### Health Check

`GET /health` prüft, ob die App ihre Datenbank wirklich nutzen kann: Die Datei muss
vorhanden und lesbar sein und die Tabellen `users`, `modules` und `grades` enthalten. Die
Verbindung ist schreibgeschützt (`mode=ro`), der Check legt also nie versehentlich eine
leere Datenbank an.

| Zustand | HTTP-Status | Antwort |
|---|---|---|
| gesund | `200` | `{"status": "ok", "checks": {"database": "ok"}}` |
| gestört | `503` | `{"status": "error", "checks": {"database": "error"}}` |

Die Antwort verrät keine Pfade oder Fehlermeldungen. Den Grund schreibt die App als
JSON-Zeile `health_failed` (mit `check` und `reason`) ins Log.

Im Container ruft Docker den Endpunkt über den `HEALTHCHECK` im [`Dockerfile`](Dockerfile)
alle 30 Sekunden auf. Nach drei Fehlschlägen hintereinander gilt der Container als
`unhealthy`. Den Zustand zeigt `docker ps` in der Spalte `STATUS`, Details liefert:

```bash
docker inspect --format '{{json .State.Health}}' <container>
```

### Health-Check-Skript

[`scripts/healthcheck.py`](scripts/healthcheck.py) fragt `/health` von außen ab und gibt
genau eine Zeile aus: `HEALTHY` oder `UNHEALTHY` mit Grund. Es braucht nur die
Python-Standardbibliothek und läuft deshalb auch ohne venv, z. B. per Cron oder aus einem
Monitoring-Tool, das den Exit-Code auswertet.

Ohne Optionen prüft das Skript den Container auf Port 8000. Mit `--url` wird eine andere
Adresse geprüft, z. B. der Entwicklungsserver. `--timeout` und `--max-dauer` setzen strengere
oder lockerere Zeitgrenzen in Sekunden.

```bash
python scripts/healthcheck.py
python scripts/healthcheck.py --url http://127.0.0.1:5000/health
python scripts/healthcheck.py --timeout 3 --max-dauer 1
```

| Exit-Code | Bedeutung |
|---|---|
| `0` | `HEALTHY`: `/health` antwortet mit `200`, alle Prüfungen `ok`, schneller als `--max-dauer` (Standard 2 s) |
| `1` | `UNHEALTHY`: App nicht erreichbar, keine Antwort innerhalb `--timeout` (Standard 5 s), Antwort `503`, zu langsam oder kein gültiges JSON |
| `2` | falscher Aufruf, z. B. keine `http(s)`-URL |

Beispiel:

```
HEALTHY: http://127.0.0.1:8000/health - HTTP 200 in 0.01 s, Prüfungen ok: database
UNHEALTHY: http://127.0.0.1:8000/health - HTTP 503, fehlerhafte Prüfung: database
```

**Ungesunden Zustand beheben:**

| Meldung | Wahrscheinliche Ursache | Behebung |
|---|---|---|
| `App nicht erreichbar (Verbindung abgelehnt)` | Container läuft nicht, ist beim Start abgestürzt oder der Port stimmt nicht | `docker ps -a` zeigt, ob der Container läuft. `docker logs <container>` zeigt den Grund, meist fehlt `GRADETRACK_SECRET_KEY` oder ist zu kurz: `.env` prüfen und neu starten. Läuft er, Portfreigabe `-p 127.0.0.1:8000:8000` und `--url` prüfen. |
| `keine Antwort innerhalb von … s` / `Antwort zu langsam` | App hängt oder ist überlastet, die Datenbank ist gesperrt | `docker logs <container>` auf `internal_error` prüfen, dann `docker restart <container>`. Tritt es wiederholt auf, Last und gleichzeitige Schreibzugriffe untersuchen. |
| `HTTP 503, fehlerhafte Prüfung: database` | Datenbankdatei fehlt, Volume nicht eingebunden, keine Leserechte oder Tabellen fehlen | Im Log steht `health_failed` mit `reason`. `OperationalError`: Ist das Volume eingebunden (`-v gradetrack-data:/data`, `docker volume inspect gradetrack-data`) und gehört `/data` dem Benutzer `gradetrack` (UID 10001)? `schema_incomplete`: Datenbank aus einer Sicherung wiederherstellen. **Achtung:** Startet der Container ohne Datenbank neu, legt die App eine neue, leere an. Vorher sichern, sonst sind die Noten weg. |
| `kein JSON` / `keine gültige HTTP-Antwort` | Unter der URL antwortet ein anderer Dienst | `--url` und Port prüfen. |

### Abhängigkeiten

Die direkten Abhängigkeiten stehen in `requirements.in`. Daraus erzeugt `pip-compile` das
Lock-File `requirements.txt` mit exakten Versionen und SHA-256-Prüfsummen. Installiert wird
immer mit `--require-hashes`, damit nachträglich veränderte Pakete auffallen.

```bash
python -m pip install pip-tools
pip-compile --generate-hashes requirements.in
```

Werkzeuge für Entwicklung und CI (`pip-audit`, `cyclonedx-bom`, `pytest`, `bandit`, `mypy`, `pre-commit`) stehen getrennt davon in `requirements-dev.in` und
sind genauso mit Hashes in `requirements-dev.txt` festgeschrieben. Erzeugt wird die Datei ohne
Kommentare:

```bash
pip-compile --generate-hashes --allow-unsafe --strip-extras --no-header --no-annotate \
    -o requirements-dev.txt requirements-dev.in
sed -i '/^#/d' requirements-dev.txt
```

### Supply Chain prüfen

Der Workflow [`supply-chain.yml`](.github/workflows/supply-chain.yml) läuft bei jedem Push und
Pull Request auf `main`, wöchentlich sowie manuell (*Actions → Supply Chain → Run workflow*):

- **Pinning:** `scripts/check-pinning.sh` schlägt fehl, wenn eine GitHub Action oder ein
  pre-commit-Hook nicht per Commit-SHA oder ein Docker-Image nicht per Digest referenziert ist. Der zugehörige
  Release-Tag jeder Action steht im Namen des jeweiligen Workflow-Schritts.
- **Bekannte Sicherheitslücken:** `pip-audit` prüft alle Pakete aus `requirements.txt` gegen
  die Python Packaging Advisory Database und schlägt bei einem Fund fehl.
- **SBOM:** `cyclonedx-py` erzeugt aus `requirements.txt` eine Software-Stückliste im
  CycloneDX-Format. Sie hängt an jedem Lauf als Artefakt `sbom`; eine aktuelle Kopie liegt in
  [`docs/evidence/sbom.cdx.json`](docs/evidence/sbom.cdx.json).

Lokal ausführen:

```bash
python -m pip install --require-hashes -r requirements-dev.txt
pip-audit -r requirements.txt --require-hashes --disable-pip
bash scripts/check-pinning.sh
cyclonedx-py requirements requirements.txt --pyproject pyproject.toml --of JSON \
    --output-reproducible --validate -o sbom.cdx.json
```


### Automatische Updates (Dependabot)

[`dependabot.yml`](.github/dependabot.yml) prüft einmal pro Woche, ob es neuere Versionen gibt,
und öffnet dafür Pull Requests:

| Ökosystem | Was | Commit-Präfix |
|---|---|---|
| `pip` | `requirements.txt`, alle Updates in einem PR | `build(deps)` |
| `github-actions` | Actions in `.github/workflows/`, alle Updates in einem PR | `ci(deps)` |
| `docker` | Base-Image im `Dockerfile` | `build(deps)` |

Bei Bedarf startet *Insights → Dependency graph → Dependabot → Check for updates* die Prüfung
sofort. Jeder Dependabot-PR durchläuft alle Pflicht-Checks und braucht wie jeder andere PR ein
Review. Updates, die wir bewusst nicht wollen, lehnen wir per Kommentar ab, z. B. den Wechsel auf
Python 3.15 in [PR #8](https://github.com/ImVage/GradeTrack/pull/8)
(`@dependabot ignore this minor version`), weil Lock-File und CI auf 3.14 abgestimmt sind.

### Code Security prüfen

Der Workflow [`code-security.yml`](.github/workflows/code-security.yml) läuft bei jedem Push und
Pull Request auf `main` sowie manuell. Über *Actions → Code Security → Run workflow* lässt sich
im Feld `ref` auch ein anderer Stand prüfen, z. B. `vulnerable`.

- **SAST:** [Bandit](https://bandit.readthedocs.io/) prüft den Python-Code auf typische
  Schwachstellen (SQL per String, schwache Hashes, hartkodierte Secrets, …).
- **Secret Scanning:** [gitleaks](https://github.com/gitleaks/gitleaks) durchsucht die
  **ganze Git-History**. Neben den Standardregeln erkennt [`.gitleaks.toml`](.gitleaks.toml)
  GradeTrack-Tokens (`gt_…`) und fest eingetragene `SECRET_KEY`-Werte.
- **Type Checker:** `mypy` im Modus `strict` (Konfiguration in `pyproject.toml`).
- **Fail Fast:** [`tests/test_fail_fast.py`](tests/test_fail_fast.py) prüft, dass ungültige
  Eingaben sofort mit 400 abgelehnt werden. Die Tests laufen mit allen anderen im Workflow
  *Dynamictest*.

Jeder Fund lässt den Lauf fehlschlagen. Die Ergebnisse stehen in der Zusammenfassung des Laufs
und als Artefakte (`bandit-report`, `gitleaks-report`, `mypy-report`). Nachweise, dass die
Werkzeuge echte Probleme finden, liegen in [`docs/evidence/`](docs/evidence/)
(`code-security_*_positivtest.txt`).

Dieselben Prüfungen laufen vor jedem Commit über [pre-commit](https://pre-commit.com/):

```bash
source .venv/Scripts/activate        # unter Linux/macOS: source .venv/bin/activate
python -m pip install --require-hashes -r requirements.txt -r requirements-dev.txt
pre-commit install                   # einmalig: Hook in .git/hooks eintragen
pre-commit run --all-files           # alle Prüfungen von Hand ausführen
```

Lokal einzeln ausführen:

```bash
bandit -c pyproject.toml -r .
mypy
python -m pytest tests/test_fail_fast.py
```

### Neue Eingabe hinzufügen

Jede Eingabe von außen wird gegen ein Pydantic-Schema aus [`schemas.py`](schemas.py) geprüft,
bevor die App sie verwendet: feste Wertebereiche, unbekannte Felder werden abgelehnt, JSON im
Strict-Modus. Ungültiges beantwortet die App sofort mit `400` und nennt das Feld. Warum wir das
so lösen und wo die Grenzen liegen, steht im [Schutzkonzept](docs/schutzkonzept.md#2-code-security-mind-1--vertiefung).

Für einen neuen Endpunkt oder ein neues Feld:

1. Schema in `schemas.py` anlegen oder erweitern, mit Typ und Grenzen (z. B. `Field(ge=1, le=30)`).
2. Die Eingabe nur über `json_eingabe(Schema)` (JSON-Body) bzw. `parameter_eingabe(Schema, …)`
   (Formular, URL-Parameter) einlesen und danach nur das zurückgegebene Objekt verwenden.
3. Werte nur über `?`-Platzhalter an SQL übergeben, nie per f-String oder `+`.
4. Ungültige Fälle in [`tests/test_fail_fast.py`](tests/test_fail_fast.py) ergänzen.

### Tests ausführen

Der Workflow [`dynamictest.yml`](.github/workflows/dynamictest.yml) führt bei jedem Push und
Pull Request auf `main` alle Tests aus (Job *Anwendungstests*, Pflicht-Check). Das Ergebnis steht
als Tabelle in der Zusammenfassung des Laufs, der JUnit-Bericht hängt als Artefakt `test-report`
an.

Lokal (ohne eigene Einstellungen, jeder Test bekommt eine eigene Datenbank):

```bash
python -m pip install --require-hashes -r requirements.txt -r requirements-dev.txt
python -m pytest
```

Dass die Tests eine fehlerhafte Änderung erkennen und den Merge blockieren, zeigt der
[Positivtest](docs/evidence/dynamisch_anwendungstests_positivtest.md).

### Dynamicscan (DAST)

Der Workflow [`dynamicscan.yml`](.github/workflows/dynamicscan.yml) greift die laufende App mit
OWASP ZAP an. Er wird von Hand gestartet: *Actions → Dynamicscan → Run workflow*, Branch wählen.
Ein Lauf dauert etwa 5 Minuten:

1. Image mit `scripts/build.sh` bauen und mit Demo-Daten starten
2. als Prüfungsamt anmelden, ZAP sendet den Token im Header `X-API-Token`
3. Full Scan: Spider, danach aktive Angriffe (SQL-Injection, XSS, …)
4. Jeder Fund ab Medium lässt den Lauf scheitern. Einzige Ausnahme ist *HTTP Only Site*, weil
   HTTPS im Betrieb ein Reverse-Proxy übernimmt.

Der Bericht steht in der Zusammenfassung des Laufs und hängt als Artefakt `zap-bericht` (HTML und
Markdown) an. Der Bericht des letzten Laufs auf `main` liegt in
[`docs/reports/dynamicscan.md`](docs/reports/dynamicscan.md). Dass der Scan echte Lücken
erkennt, zeigen die Positivtests [SQL-Injection](docs/evidence/dynamisch_dast-sqli_positivtest.md)
und [Cross Site Scripting](docs/evidence/dynamisch_dast-xss_positivtest.md).

---

## Projektstruktur

```
GradeTrack/
├── gradetrack.py        # Anwendung (Routen, Auth, Datenbankzugriff, Logging)
├── schemas.py           # Eingabeschemas (Pydantic) für Fail Fast
├── templates/           # HTML-Templates (Login, Dashboard)
├── static/              # CSS, JavaScript und Bilder
├── Dockerfile           # Container-Image (Base per Digest, Non-Root, gunicorn, HEALTHCHECK)
├── .env.example         # Vorlage für Laufzeit-Einstellungen (.env nie committen)
├── requirements.in      # direkte Abhängigkeiten
├── requirements.txt     # Lock-File mit Versionen und Hashes (generiert)
├── requirements-dev.*   # Werkzeuge für Tests und CI, mit Hashes
├── pyproject.toml       # Projekt-Metadaten und Konfiguration (pytest, Bandit, mypy)
├── .pre-commit-config.yaml  # Prüfungen vor jedem Commit
├── .gitleaks.toml       # eigene Regeln fürs Secret Scanning
├── .github/
│   ├── dependabot.yml   # automatische Updates
│   └── workflows/       # Supply Chain, Code Security, Dynamictest, Dynamicscan
├── docs/
│   ├── schutzkonzept.md # Schutzkonzept mit Nachweisen und Restrisiken
│   ├── img/             # Diagramme (Excalidraw)
│   ├── evidence/        # Nachweise und Positivtests
│   └── reports/         # Bericht des letzten Dynamicscan-Laufs
├── scripts/             # build.sh, check-pinning.sh, healthcheck.py
└── tests/               # Anwendungstests (pytest)
```

Die Diagramme in `docs/img/` sind `.excalidraw.svg`-Dateien. Sie werden als Bild angezeigt
und lassen sich in [excalidraw.com](https://excalidraw.com) direkt öffnen und weiter
bearbeiten (*Menü → Öffnen*), denn die Szene ist in der SVG eingebettet.
