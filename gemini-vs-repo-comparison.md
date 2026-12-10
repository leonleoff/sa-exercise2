# Comparison: Gemini PDF vs. Repo

> **Temporary working file, not part of the submission.** It sits next to `requirements/` on purpose and should be deleted once both versions are merged.

| | Version |
| :--- | :--- |
| **Gemini PDF** | [`requirements-specification (1).pdf`](<requirements-specification (1).pdf>), 38 pages, "Version 1.1", dated 9 Dec 2026. Generated with Gemini. |
| **Repo** | `requirements/` at commit `bf576a4`, which includes the updated domain model. Today's decisions E1a–E4b are in the Decision Log in [`traceability-matrix.md`](requirements/traceability/traceability-matrix.md). |

Each point below follows the same pattern:

- **Gemini:** what the PDF says
- **Repo:** what the repo says
- **→ Recommendation:** what to take over, what has to change, and why

---

## 0. Key takeaways

1. **The Gemini PDF is a draft of the consolidated `requirements-specification.pdf` that Task 11 asks for.**
   - The repo only has a 1-page placeholder for this file.
   - Gemini's structure is the most valuable part: IEEE 830 sections 1–3 plus Appendices A–H. The repo has nothing like it yet.
2. **Gemini was written before today's decisions (E1–E4) and contradicts all of them.**
   - It uses "Routine" and "KeyPose".
   - It keeps the URL import and the timing feedback (UC7).
   - It uses estimated ms/fps values.
   - In all these cases the repo is the current team state.
3. **Gemini uses its own numbering:** FR-01–FR-59, NFR-01–NFR-41, DC-01–DC-07, and goals G2.4, G3.3 and G3.4.
   - The same ID often means a different requirement. Example: Gemini FR-33 is mirror mode, repo FR-33 is Pose-by-Pose.
   - **Never copy Gemini IDs.** Copy the content and give it repo IDs (new FRs from FR-57 onwards).
4. **Gemini fills several real gaps in the repo:**
   - UC6 specification
   - ISO 25010 selection and justification
   - stakeholder descriptions and conflicts
   - business rules for the domain model
   - definitions for Camera and CameraFrame
   - structure of the V&V report and of the traceability matrix
   - the Schmid et al. rationale
5. **Gemini contains AI artefacts and unverifiable claims** that must not end up in the submission, e.g. "Grader-Audited", scripts and folders that do not exist, and checks that were never run (see Section 13).
6. **Suggested way to merge:**
   - The repo Markdown files stay the source of truth.
   - Take Gemini content into these files, with repo IDs and repo terms.
   - At the end, build the final PDF from the Markdown files, using Gemini's structure as the template.

---

## 1. Overall structure (consolidated PDF)

- **IEEE 830 §1 Introduction** (purpose, scope, definitions, references, overview)
  - **Gemini:** p. 2.
  - **Repo:** missing; the README only has an overview and the scope.
  - **→ Adopt as the base for the final PDF.** Rewrite the scope paragraph to match E1–E4 and take the exclusions from the README.
- **IEEE 830 §2 Overall Description** (product perspective, functions, user characteristics, constraints, assumptions)
  - **Gemini:** p. 3–4.
  - **Repo:** missing.
  - **→ Adopt.** Two useful extras:
    - §2.3 describes the users (amateurs, about 2 m from the screen, no ML knowledge). This text can also fill the empty SH-03 description.
    - §2.1 describes the architecture tasks without pattern names, which supports E11 option A.
- **§2.6 Apportioning of requirements**
  - **Gemini:** missing. **Repo:** missing. It is in the IEEE template.
  - **→ Add.** This is the right place for future work: URL import (E2), timing feedback (E3), several cameras or a smartphone (E4b), more learning modes.
- **§3.1 External interfaces** (camera, video import, keyboard)
  - **Gemini:** p. 5.
  - **Repo:** only scattered across NFR-36, NFR-50 and NFR-51.
  - **→ Adopt without the HTTP/URL interface (E2).**
- **§3.4–3.7** (storage, design constraints, standards, attributes)
  - **Gemini:** p. 12–13.
  - **Repo:** missing.
  - **→ Keep them short in the final PDF and only reference NFR IDs.** Problems in Gemini's version:
    - "temp file + rename", "Ports & Adapters", "Strategy" and "EMA filter" are design decisions.
    - GDPR and UrhG are laws, not standards.
    - Gemini puts every NFR under "3.3 Performance".
  - Task 8 does not need these sections in `non-functional.md`.

## 2. Terminology and scope (conflicts with today's decisions)

| Topic | Gemini | Repo | → Recommendation |
| :--- | :--- | :--- | :--- |
| The choreography | "Routine" everywhere | **Dance Routine** (E1b) | Keep the repo |
| The poses to reproduce | `KeyPose`; `ReferencePose` = one pose per frame | **ReferencePose** *is* the key pose, only these are stored (E1c) | Keep the repo. This is a change in meaning, not just in name. |
| Alternative modes | "Alternative Learning Strategies" incl. a timing mode | **learning mode**, only Pose-by-Pose (E1d, E3) | Keep the repo |
| SH-04 | "Dance Teacher (Validator/Tester)" | **Dance Instructor** (E1e) | Keep the repo |
| URL import | Optional, with "External Video Host" actor, FR-03, FR-57 | **Removed** (E2) | Keep the repo |
| Timing feedback | UC7, FR-48, NFR-14, G3.4 | **Removed** (E3) | Keep the repo |
| Real-time values | NFR-01 ≤150 ms p95, ≤500 ms frame age, ≥15 fps, 300 ms transition | **No estimated values**, checked by usability test and behaviour (E4) | Keep the repo |
| Cameras | Excludes "multi-camera setups" | One camera; several cameras or a smartphone are future work (E4b) | Keep the repo |
| UC names | "UC3 Manage & Select Dance Routines", "UC5 Practice Routine …" | "UC3 Select Dance Routine", "UC5 Practice Dance Routine …" | Keep the repo for now. UC3 depends on whether "Delete" gets its own UC. |
| Exclusions | Additionally "group dancing", "no cloud storage or sharing" | Not listed | **Add both** to the README. They are true and match RS-07. |
| Code identifiers in requirements | `Comparison.matched == true`, `timestampMs`, `poseByPose`, … | Plain language | Keep the repo. Gemini's names do not match the domain model. |

## 3. Functional requirements

- **Numbering**
  - Gemini has 3 additional FRs, so everything after them is shifted:

    | Gemini | Repo |
    | :--- | :--- |
    | FR-01–07 | FR-01–07 |
    | FR-08 | new |
    | FR-09–32 | FR-08–31 |
    | FR-33 | new |
    | FR-34–40 | FR-32–38 |
    | FR-41 | new |
    | FR-42–59 | FR-39–56 |

  - **→ Keep the repo IDs.** The NFRs, use cases and matrix point to them.
- **New FRs worth adopting** (as FR-57 onwards)
  - **Maximum video length**
    - **Gemini:** FR-08 (p. 6), configurable, default 3 min, 1080p `[A]`.
    - **Repo:** missing; NFR-51 says 5 min, OC-1 says 3 min.
    - **→ Adopt if E7 = 3 min.** Then set NFR-51 and the NFR-07 example to 3 min. This closes NG-03.
  - **Mirror mode**
    - **Gemini:** FR-33 (p. 7), live view mirrored by default, can be switched off, left/right labels stay anatomical.
    - **Repo:** missing.
    - **→ Adopt if E5 = mirror mode.** Gemini is still missing two things:
      - the rule for which side is compared after mirroring
      - left/right values in `JointType`; FR-41 already says "Left elbow"
  - **Camera lost during practice**
    - **Gemini:** FR-41 (p. 7): notice, pause, keep progress, reconnect or exit.
    - **Repo:** this behaviour only exists as NFR-26, and NG-01 says an FR is missing.
    - **→ Adopt.** This closes NG-01.
- **Wording improvements for existing repo FRs**
  - **FR-04:** if a name already exists, ask or add a number suffix; never overwrite (Gemini FR-04).
  - **FR-02:** add "(H.264)", which matches NFR-51.
  - **FR-34:** take three phrases from Gemini FR-36:
    - "matched **continuously** for the hold duration"
    - "configurable" (E6)
    - "except for an explicit manual skip" (E9)
  - **FR-48:** add "as an explicit override of match-gated progression" (Gemini FR-51). This resolves OI-04, if E9 = skip allowed.
  - **FR-40:** add "and a cue that does not rely on colour alone" (Gemini FR-43). This closes NG-02 and matches NFR-34.
  - **FR-44:** joints below the visibility threshold are left out of the deviation (Gemini FR-47). This gives NFR-21 an FR to trace to.
  - **FR-22:** default visibility threshold 0.5 `[A]` (Gemini FR-23). Adopt only if the team agrees.
  - **FR-56:** Gemini FR-59 drops the hidden maintainability clause, which the repo wanted to do anyway (it belongs in NFR-41).
  - **Small additions:** FR-50 "releases the camera"; FR-52 "over any network"; FR-16 show the number of poses.
  - **FR-10:** link it to the key pose criterion once E8 is decided. Gemini mixes options A and C.
- **Keep the repo version:**
  - FR-43: Gemini ties it to ms/fps values (E4).
  - FR-46: keyboard control is already covered for all actions in NFR-36.

## 4. Non-functional requirements

- **Overall:** the repo's NFR set is better. It has more measurable criteria, it splits requirements properly, and it matches E1–E4b.
- **ISO 25010 selection and justification** (most important gap for Task 8)
  - **Gemini:** p. 9 has a table with 7 characteristics, each with a priority, a justification and its QG.
  - **Repo:** missing; only section headings.
  - **→ Adopt as a new section in `non-functional.md`, with these fixes:**
    - Say which ISO version is used (2011: 8 characteristics; 2023: 9, adds Safety).
    - List the characteristics that were **not** selected, with a reason.
    - Rate Compatibility separately (low, since the app uses no network).
    - Decide on Safety, because RS-12 mentions health risk.
    - Replace KeyPose, Routine and DC-xx.
- **Quality goal names**
  - **Gemini:** uses the names from the goal model.
  - **Repo:** says "inferred".
  - **→ Use the exact goal model names** and delete the "inferred" note.
- **OC-3** (development and build context)
  - **Gemini:** has a text for it.
  - **Repo:** OC-3 was deleted, but NFR-41–45 and 47–49 still refer to it.
  - **→ Adopt if E10 = restore OC-3.** Write "assumed Windows 11 and macOS".
- **OC-2** (reproducible tests)
  - **Gemini:** 3 routines by 2 team members, with an annotation rule.
  - **Repo:** at least 3 persons × at least 3 Dance Routines.
  - **→ Keep the repo's numbers.** NFR-17 needs different body heights, which 2 people cannot cover. Take the "written annotation rule" idea once E8 is decided.
- **Mapping:** almost every Gemini NFR has a repo counterpart. Some notes:
  - **Only in the repo, keep them:** NFR-05, 06, 08, 09 and 32.
  - **Only in Gemini:** NFR-14 timing feedback. Do not adopt (E3).
  - **Gemini merges 5 pairs** that the repo split on purpose, while claiming to be "strictly atomic". Keep the repo.
  - **Tracking gaps:** Gemini says "≤5 frames", the repo NFR-23 says 200 ms, time-based on purpose. Keep the repo.
- **Small improvements to adopt**
  - **NFR-36:** "operable by keyboard shortcuts; presenter remotes work via standard keys (Page Up/Down)"; add "restart".
  - **NFR-41:** drop the "1 person-day" effort, which matches the earlier review comment.
  - **NFR-35:** add "13–15″ screen" and checking by inspection, so the 1.5 % rule becomes checkable.
  - **NFR-31:** add "across 5 test poses".
  - **NFR-47:** add maximum length and resolution to the config list (after E7).
  - **NFR-32 vs. NFR-22:** both cover a lost body with different times. Limit NFR-32 to calibration (FR-23), as Gemini does.
- **Conflicts (NC-01–04):** keep the repo. Gemini adds ms budgets and filter names (E4, design). Gemini has no gaps list and no ID mapping; keep the repo's.

## 5. Stakeholders (Gemini Appendix A)

- **Descriptions of SH-02 to SH-05**
  - **Gemini:** full role descriptions.
  - **Repo:** TODO.
  - **→ Adopt.** This closes a Task 2 gap. Needed changes:
    - SH-04 → Dance Instructor; KeyPose → ReferencePose.
    - Do not fix the "mirrored" view (E5) or "≤3 min" (E7) before those decisions.
    - Remove "40 % of final grade", which cannot be checked.
- **Prioritization**
  - **Gemini:** defines the axes, quadrants, a strategy per quadrant and a rationale per stakeholder.
  - **Repo:** only "1 (low) to 5 (high)".
  - **→ Adopt the axis definitions and the rationales.** Check Gemini's quadrant letters against the lecture slides first, because they look swapped.
- **Scores of SH-04 / SH-05**
  - **Gemini:** SH-04 2.7/3.3, SH-05 3.8/4.2.
  - **Repo:** SH-04 2.7/3.5, SH-05 3.4/3.3.
  - **→ The team decides.** Gemini at least fixes "supervisor has less influence than instructor". After deciding, regenerate `stakeholder-matrix.pdf`.
- **Conflicts between stakeholder concerns** (required by Task 2)
  - **Gemini:** SC-01 to SC-04.
  - **Repo:** TODO.
  - **→ Adopt the table, but rewrite the resolutions:**
    - SC-01: cite repo NFRs instead of ≤150 ms (E4).
    - SC-02: only local files (E2).
    - SC-03: timing was removed (E3).
    - SC-04: keep the repo's OC-2 numbers.
  - **Add SC-05:** the instructor may want recordings vs. the learner's privacy (FR-53).
- **Bystanders at home**
  - **Gemini:** a note on other people in the camera image.
  - **Repo:** missing.
  - **→ Adopt as a note under SH-03** (FR-06, FR-53).

## 6. Requirements sources (Gemini Appendix B)

- **References [1]–[14]**
  - **Gemini:** the same URLs and DOIs as the repo, with the same check date. Gemini took them from the repo and found no new sources.
  - **→ Nothing to adopt.**
- **RS-04 (Just Dance)**
  - **Gemini:** lists the differences (fixed catalogue, score, no stop per pose, no hint per joint).
  - **Repo:** "TODO (Leo) check how similar".
  - **→ Take the list of differences.** Only write "verified" if Leo really checked it.
- **RS-06**
  - **Gemini:** "no persistent storage of camera frames, full deletion of a Dance Routine".
  - **Repo:** "deletable recordings", which is unclear because nothing is recorded (FR-53).
  - **→ Adopt Gemini's wording.**
- **RS-09 (ISO 9241-110)**
  - **Gemini:** links concrete requirements (NFR-34–36, FR-05, FR-26).
  - **→ Adopt the links.** Gemini's principle names are from the 2006 edition, so fix or drop them.
- **RS-03, RS-10, RS-11**
  - **Gemini:** stronger claims than the repo, e.g. "improves learning", "low latency".
  - **→ Keep the repo's careful wording** unless someone reads the papers.
- **RS-01**
  - **Gemini:** cites `exercise-1-piba.pdf`, which does not exist.
  - **→ Take the fuller description, but not the filename.**

## 7. Domain model (Gemini Appendix C)

- **Business rules / constraints** (Task 4 asks for "constraints")
  - **Gemini:** DC-01 to DC-07.
  - **Repo:** missing; only a TODO.
  - **→ Adopt as a "Business Rules" section in `domain-model.md`** and add the rule IDs to the FR trace column. Per rule:
    - **Adopt now:**
      - DC-02: at least 2 poses, in time order.
      - DC-04: the same normalization for both poses.
      - DC-05: hide joints that are not visible; lost tracking.
      - DC-07: never store or send frames; delete completely.
    - **Adopt after a decision:**
      - DC-01: key pose criterion (E8).
      - DC-03: limits (E7).
      - DC-06: hold time and skip (E6, E9).
    - **Missing in Gemini:** the rule for which side is compared in mirror mode (E5).
- **Camera / CameraFrame**
  - **Gemini:** definitions on p. 21.
  - **Repo:** TODO.
  - **→ Adopt.**
- **Associations missing from the repo diagram**
  - **Gemini:**
    - PracticeSession → Feedback (0..*)
    - PracticeSession → Comparison (0..*)
    - PracticeSession → active ReferencePose (0..1)
    - PracticeSession → Camera (1)
  - **→ Add them to the diagram.** Then the FR term "Active ReferencePose" exists in the model, and a tracking hint can exist without a Comparison.
- **Attributes / enums**
  - **Gemini:**
    - `Keypoint.confidence`
    - `FeedbackKind.trackingHint`
    - `PracticeSession.learningMode`
    - `Deviation.level`
    - `JointType` with left/right
  - **→ Adopt, with these changes:**
    - LearningMode is only `poseByPose` (E3).
    - The level values are small/large, as in FR-40 and NFR-34.
    - Fix the diagram typo `state: sessionState`.
  - **Do not adopt:** ms timestamps, `keyPoseCount` and storage details.
- **Conflicts:** `Routine`, `KeyPose`, "URL" and `timing` in the enums contradict E1–E3. Keep the repo.

## 8. Goal model (Gemini Appendix D)

- **G2.4 "Validate Camera Setup"** (under G2.2, for UC4)
  - **Gemini:** has it.
  - **Repo:** missing, but OI-02 proposes exactly this.
  - **→ Adopt.** This closes OI-02.
- **G3.3 "Control Practice Playback"** (for UC8)
  - **Gemini:** has it.
  - **Repo:** missing (OI-01).
  - **→ Adopt the goal.** Where to put it is the team's call: Gemini puts it under G3.1; an alternative is a separate goal under G1.
- **G3.4 Timing Feedback**
  - **→ Do not adopt (E3).**
- **T2 / T3**
  - **Gemini:** neutral names ("Decouple …", "Encapsulate Pluggable Learning Modes"), without pattern names.
  - **Repo:** "Ports & Adapters", "Strategy Pattern".
  - **→ Adopt if E11 = no pattern names.**
- **Quality goals**
  - **Gemini:** adds a copyright link from SH-02 to QG4.
  - **→ Adopt that link.** Do not adopt Gemini's QG1 rationale, which uses ≤150 ms (E4). Fill the NFR ranges with repo IDs.
- **Other conflicts:** G2.1 "Extract KeyPoses … optional URL" and G3.2 "Learning Strategies" conflict with E1–E3. Keep the repo.

## 9. Use case specifications (Gemini Appendix E)

- **UC6 (spec 3)**
  - **Gemini:** a complete specification (p. 30).
  - **Repo:** almost all TODO.
  - **→ Use it as the base.** This is the biggest gain for Task 6, which asks for three specifications. Needed fixes:
    - KeyPose → Active ReferencePose.
    - Remove the ms values; use the E4 wording from NFR-01/02.
    - minor/major → small/large.
    - Remap all FR/NFR IDs.
- **UC5 (spec 2)**
  - **Gemini:** complete postconditions, hold time in the main flow, progress display, and "repeat or back to selection" at the end.
  - **Repo:** postconditions are TODO.
  - **→ Adopt.** This also fixes two contradictions inside the repo:
    - Repo step 8 says "ends the session", but FR-36 offers repeat or back.
    - The repo precondition contradicts FR-25 (calibration override).
  - **Do not adopt:** "300 ms" (E4), default mirroring (E5 still open), timing (E3).
  - **Tracking loss:** Gemini says "5 frames"; keep the repo's 200 ms.
- **UC1 (spec 1)**
  - **Gemini:** checks the file in the main flow; if there is more than one person, it warns and lets the user choose.
  - **Repo:** stops the extraction. That contradicts the repo's own FR-06 ("warn").
  - **→ Adopt Gemini's flow for this case.** Also adopt postconditions with "stored atomically" and "no re-extraction", plus header rows with related FRs, NFRs and goals.
  - **Do not adopt:** "External Video Host" and URL alternatives (E2).
- **All three specifications:** remove "Version 1.1 (Reference Specification)".

## 10. V&V report (Gemini Appendix F)

- **Performed checks**
  - **Gemini:** a table VC-01 to VC-07.
  - **Repo:** TODO.
  - **→ Adopt the table structure, but rewrite every result.** Gemini says "passed after revision" for fixes that were never made in the repo (see Section 13).
- **Sources consulted**
  - **Gemini:** cites RS-03 to RS-12; all exist in the repo.
  - **→ Adopt.**
- **Stakeholder validation**
  - **Gemini:** an honest "Pending" table with planned sample sizes and 5 questions.
  - **Repo:** only the Tally link.
  - **→ Adopt the structure, with these changes:**
    - Use the **real Tally questions**. Gemini's question 4 asks about URL import and UC7, both now removed.
    - Only keep the sample sizes if they are the real plan.
    - Remove the instruction "Replace the Pending rows …".
- **Results**
  - **Gemini:** none. **Repo:** none.
  - **→ Can only come from the real survey.**
- **Issues found**
  - **Gemini:** a wider table format.
  - **→ Adopt the format; fill in the resolutions from our Decision Log.** Many of Gemini's resolutions contradict E1–E4 or depend on open decisions.
- **Validated vs. assumed** (Task 9 asks for this explicitly)
  - **Gemini:** adds V1–V4 ("checked against source") and A1–A7.
  - **Repo:** only A1–A4, all TODO.
  - **→ Adopt V1–V4 after re-checking the sources.** Fix these assumptions:
    - A4: 3 vs. 5 min (E7).
    - A5: depends on E8.
    - A6: ms/fps values (E4).
    - A1 refers to "DC-07"; use the new rule ID.

## 11. Traceability and changelog (Gemini Appendix G)

- **Matrix**
  - **Gemini:** filled in completely, with an extra stakeholder column, a UC ↔ FR/NFR table and a coverage summary.
  - **Repo:** FR/NFR columns are TODO; the G2, G3 and T1–T3 rows are missing.
  - **→ Adopt the structure, but rebuild every ID from the repo.** Gemini's rows contain UC7, G2.4/G3.3/G3.4, DC-xx and wrong FR/NFR numbers. Its counts ("59/59", "41/41") do not match the repo.
- **Changelog**
  - **Gemini:** lists changes that never happened in the repo: OC-3 restored, 41 NFRs, DC-01–07, `goal-model.json`, SH-04/05 corrected, and so on.
  - **→ Keep the repo's Decision Log** and fill the per-task summary from the real commits. Take over Gemini items only once they are really done.

## 12. AI usage statement (Gemini Appendix H)

- **Schmid et al. justification**
  - **Gemini:** principle 3 and a column "Rationale (Schmid alignment)".
  - **Repo:** missing.
  - **→ Merge into the repo table.** Check the paraphrase against arXiv:2505.16697.
- **Usage log**
  - **Gemini:** has unverified details, e.g. dates, and "Team OpenRouter LLMs" without model names. It credits an "Antigravity AI Assistant" for a folder that does not exist.
  - **→ Every owner writes their own row.** Two tools are **missing in both versions:**
    - **Gemini itself:** name the exact model.
    - **Claude Code (Claude Opus 5.5):** repo setup, decision log, this comparison.
  - Sheet 2 Task 1 says to use AI through the team's OpenRouter access. Any tool used outside it must be named and justified.
- **Privacy**
  - **Gemini:** "No AI used for stakeholder data."
  - **→ Rephrase as "survey data is anonymised before any AI processing".**

## 13. AI artefacts and unverifiable claims (do not take over)

- **Self-descriptions:**
  - "Reference Solution" and "Version 1.1 (Grader-Audited Reference Package)" (p. 1). No grader audit took place.
  - "Compiled programmatically … via `build_specification_pdf.py`" and "synchronized with `requirements-reference/`" (p. 1). Neither exists.
- **Files that do not exist:**
  - `stakeholder-matrix.py`, `domain-model.py`, `domain-model.svg`
  - `goal-model.json`, `goal-model.py`, `use-case-diagram.py`
  - `exercise-1-piba.pdf`
- **Checks that were never run:**
  - "Python cross-reference audit: 0 dangling, 0 orphans" (p. 31, 34, 36, 38).
  - "Passed after revision" for fixes that are not in the repo: pattern names in T2/T3, SH-04/05 scores, OC-3, UC6, business rules, 41 NFRs.
  - "Every AI draft is checked … by automated cross-reference scripts."
- **False claims about the content:**
  - "41 strictly atomic NFRs" (p. 9): several of them bundle more than one criterion.
  - "The team evaluated all eight ISO characteristics": there is no record of this.
  - "Mixed AND/OR on G2" (GM-01): in the repo, G2's children are all AND.
- **Validation that did not happen:**
  - "validated via field comparison" (p. 2).
  - "rubric reviewed with SH-04".
  - SH-03 "represented through interviews and prototype usability testing".
  - RS-04 "differences verified".
- **Numbers with no basis:**
  - all ms/fps values (E4)
  - the SH-04/05 scores
  - "40 % of final grade"
  - "≤4 GB RAM / ≤80 % CPU" stated as a constraint
  - "within 2 s" disconnect detection
- **Source claims:** "RS-10 shows that delayed feedback confuses learners". The source does not say that.
- **Lecture slide numbers** (SA02, SA03, SA04, SA05): not checked, because the slides are not in the repo.
- **Figure 1 (use case diagram):** shows "Learner" and "External Video Host", so it is not the repo diagram.
- **Text written for the team, not for the reader:** "Replace the Pending rows …", "team review required before adopting".

## 14. Open decisions: Gemini's choice

| Decision | Gemini chooses | Matches the PLAN recommendation? |
| :--- | :--- | :--- |
| **E5** Mirror mode | Yes, mirrored by default, can be switched off (FR-33) | Yes. Still missing: the comparison rule for which side is compared. |
| **E6** Hold time | 0.5 s, configurable (FR-36) | Yes |
| **E7** Maximum length | 3 min, configurable (FR-08) | Yes. Then NFR-51 changes from 5 to 3 min. |
| **E8** Key pose criterion | Mix of stability/angle change and at least 0.5 s spacing (DC-01) | Partly. PLAN option A also has a 2 s fallback. |
| **E9** Manual skip | Allowed as an explicit override (FR-51) | Yes |
| **E10** OC-3 | Restored (development/build) | Yes |
| **E11** Pattern names | Goal model without them, but §3.5 names them | Half. Remove them from §3.5 as well. |
| **E12** Template | IEEE 830 | Yes |

## 15. Problems in the repo found along the way

- README line 39 still says "NFR-01–NFR-29".
- The overview of `non-functional.md` names Ports & Adapters and Strategy (E11).
- NFR-50 could be read as two cameras at once. Add "one at a time" (E4b).
- NFR-13 and NFR-26 each contain several criteria, which breaks the repo's own §1.1 rule.
- UC1: the exception "stops extraction" contradicts FR-06 ("warn").
- UC5: step 8 contradicts FR-36, and the precondition contradicts FR-25.
- `JointType` has no left/right, but FR-41 uses "Left elbow" as an example.

## 16. Suggested merge order

1. **Decide E5–E12** (Section 14). Many of the merges depend on them.
2. **Domain model:** business rules, Camera/CameraFrame, missing associations and attributes (Section 7).
3. **Goal model:** add G2.4 and G3.3, make T2/T3 neutral (Section 8).
4. **Use cases:** fill UC6 from Gemini; fix UC1 and UC5 (Section 9).
5. **FRs:** add new FRs from FR-57 onwards and the wording improvements (Section 3).
6. **NFRs:** ISO 25010 section, OC-3, small fixes (Section 4).
7. **Stakeholders and sources** (Sections 5–6).
8. **V&V, traceability, AI statement** (Sections 10–12).
9. **Final PDF:** build it from the Markdown files, using Gemini's IEEE 830 structure (Section 1). Then delete this file and the Gemini PDF from the repo.
