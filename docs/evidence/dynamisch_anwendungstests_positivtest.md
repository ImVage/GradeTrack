# Positivtest Anwendungstests: fehlende Rollenprüfung

> [!WARNING]
> Der Branch `test/positivtest-rollenpruefung` enthält absichtlich fehlerhaften Code und wird
> nie gemergt.

Die Anwendungstests erkennen eine fehlerhafte Änderung an der Rechteprüfung und blockieren den
Merge nach `main`, obwohl der Pull Request bereits freigegeben war.

| | |
|---|---|
| Werkzeug | pytest im Workflow [`dynamictest.yml`](../../.github/workflows/dynamictest.yml), Job *Anwendungstests* (Pflicht-Check im Ruleset für `main`) |
| Lauf | [Dynamictest #3](https://github.com/ImVage/GradeTrack/actions/runs/45901424751) vom 26.11.2026: **fehlgeschlagen**, 29 von 30 Tests bestanden |
| Pull Request | [#10](https://github.com/ImVage/GradeTrack/pull/10) „NICHT MERGEN“, nur zum Nachweis freigegeben, Merge gesperrt |
| Branch | [`test/positivtest-rollenpruefung`](https://github.com/ImVage/GradeTrack/tree/test/positivtest-rollenpruefung), Commit [`e5d41cb`](https://github.com/ImVage/GradeTrack/commit/e5d41cb) |
| Basis | `main` nach [PR #9](https://github.com/ImVage/GradeTrack/pull/9) (Commit `d202eb3`) |

## Fehlerhafte Änderung

Beim Bestätigen einer Note über die API wird nur noch geprüft, ob jemand angemeldet ist, nicht
mehr, ob er zum Prüfungsamt gehört (`gradetrack.py`):

```diff
 @app.post("/grades/<int:grade_id>/approve")
-@registrar_required
+@login_required
 def approve_grade(grade_id):
```

Damit könnten Studierende ihre eigenen Noten bestätigen. Auf `main` steht hier weiterhin
[`@registrar_required`](https://github.com/ImVage/GradeTrack/blob/fcb72cf/gradetrack.py#L948-L951).

## Ergebnis

| Test | Ergebnis |
|---|---|
| [`test_rollen::test_student_darf_note_nicht_bestaetigen`](https://github.com/ImVage/GradeTrack/blob/fcb72cf/tests/test_rollen.py#L4-L8) | ❌ fehlgeschlagen |
| übrige 29 Tests | ✅ bestanden |

Der Test meldet sich als Student an, ruft `POST /grades/3/approve` auf und erwartet `403`
sowie eine Note, die weiter `pending` ist. Mit der Änderung wird die Note bestätigt, der Test
schlägt fehl und damit der Job *Anwendungstests*.

Weil der Job im Ruleset als Pflicht-Check gesetzt ist, zeigt GitHub im Pull Request
„Merging is blocked due to failing merge requirements“, obwohl ein Approval vorliegt. Die
fehlerhafte Änderung kann so nicht nach `main` gelangen.

## Reproduzieren

Pull Request #10 zeigt Check und Merge-Sperre dauerhaft. Lokal auf dem Branch:

```bash
git switch test/positivtest-rollenpruefung
python -m pip install --require-hashes -r requirements.txt -r requirements-dev.txt
python -m pytest tests/test_rollen.py
```

Erwartet: `test_student_darf_note_nicht_bestaetigen` schlägt fehl, die übrigen Tests bestehen.

## Grenzen

Die Tests finden nur Fehler, für die es einen Test gibt. [`tests/test_rollen.py`](../../tests/test_rollen.py)
prüft die drei API-Aktionen des Prüfungsamts (Note bestätigen, Note löschen, Benutzer anlegen)
jeweils für beide Rollen. Für dieselben Aktionen in der Weboberfläche
(`/ui/grades/<id>/approve`, `/ui/grades/<id>/delete`, `/ui/users/add`) gibt es keinen
Rollentest. Fiele dort die Prüfung weg, bliebe der Lauf grün.
