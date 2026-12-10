# Review-Liste vor der Abgabe (nicht abgeben, vor dem Commit löschen)

Stand 10.12.2026, Branch `finished-exercise`, nichts committet.
Abgabe = ZIP des Ordners `requirements/` (enthält nur Abgabedateien, Struktur nach Task 11).

```bash
cd /home/lel/uni/sa/sa-exercise2 && zip -r requirements.zip requirements
```

## 1. Bitte vom Team bestätigen (sonst steht etwas Falsches drin)

- [ ] **AI Usage Statement** (`ai-usage/ai-usage-statement.md`, Abschnitt 2): Die Zeile "First drafts of the artifacts" sagt nur "AI assistance as planned, used by the author of each artifact". Jede:r prüft, ob das für das eigene Artefakt stimmt (welches Tool genau?).
- [ ] **AI Usage Statement**: Gemini-Modellname und ob die OpenRouter-/Kursregeln eingehalten wurden. Claude Code ist für Synchronisierung, Diagramme, PDF und Umfrage-Einarbeitung genannt. Das bitte so lassen, es ist ehrlich und wird verlangt.
- [ ] **Interviews**: Im V&V-Report steht jetzt nur die Umfrage (n = 10) als Validierung. Falls es doch Interviews mit Tanzlehrer:innen gab, bitte nachtragen.
- [ ] **Stakeholder-Ratings** (`stakeholders/stakeholder-table.md`): SH-05 Einfluss 4.5, SH-04 2.5 usw. Passt das für alle?

## 2. Entscheidungen, die ich anders gemacht habe als vorher besprochen

- **E10 / NFR ver4**: Die Version 4 der NFRs aus dem Team wurde komplett übernommen: kein OC-3, sondern ein eigener Kontext pro NFR, und NFR-14 = 20 Routinen. Die Datei `non-functional ver4.md` ist gelöscht, ihr Inhalt steht in `non-functional.md`.
- **Domänenmodell**: Die Komposition "has" (DanceRoutine → ReferencePoseSequence) ist wieder drin, zusätzlich zu "extracted from". Außerdem heißt "initiates" jetzt "practises", und die neue Klasse `Section` ist für den Section Loop.

## 3. Umgesetztes Feedback zu NFR ver4

Details stehen in `nfr-review-notes.md` (Repo-Root, nicht Teil der Abgabe):

- "key pose" ist überall durch "ReferencePose" ersetzt, die Regel heißt jetzt **"ReferencePose rule" (BR-01)**, auch im Domänen-Diagramm.
- NFR-29 und NFR-37 waren schon ohne URL (E2).
- NFR-36 ist zurückgezogen und jetzt **FR-67** (Tastatur/Presenter, Priorität C).
- Bei NFR-41 läuft die Verifikation jetzt über den Section-Loop-Modus statt über einen Dummy-Modus.
- Andere NFRs wurden bewusst **nicht** verschoben; die Begründung steht in `nfr-review-notes.md`.

## 4. Inhaltliche Risiken (stehen offen im V&V-Report, nur zur Kenntnis)

- **A7**: Die Umfrage zeigt, dass alle aus Kursvideos lernen, und die zeigen meist zwei Tänzer:innen. Wir bleiben trotzdem bei "genau ein:e Tänzer:in im Video" (E14) und begründen das mit dem Üben nur der Leader- oder Follower-Schritte.
- **A6**: 3 von 10 würden nur TV oder Handy nutzen. Das ist out of scope.
- **VC-07** im V&V-Report erwähnt, dass der Gemini-Entwurf falsche Aussagen enthielt und wir KI-Inhalte deshalb geprüft haben.

## 5. Dateien außerhalb von `requirements/`

- Gelöscht: Gemini-PDF und `gemini-vs-repo-comparison.md`.
- `survey-output.md` (Repo-Root) ist noch getrackt, aber nicht Teil des ZIPs. Behalten oder löschen?
- `nfr-review-notes.md`: Antwort an das Team zum NFR-Feedback, nicht Teil des ZIPs.
- Diese Datei `REVIEW.md` vor dem Commit löschen.

## 6. PDF

- `requirements-specification.pdf` (49 Seiten, IEEE 830) wird aus den Markdown-Dateien gebaut. Wenn ihr beim Review noch etwas in den `.md` ändert, muss die PDF neu gebaut werden.
- Die Build-Skripte liegen in `/home/lel/uni/sa/spec-build/` (außerhalb des Repos).
- Deckblatt: Version 1.0, Datum 11 December 2026.
