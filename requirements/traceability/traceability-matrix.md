# Traceability Matrix & Revision Changelog

This document links goals (`G*`, `QG*`, `T*`), use cases (`UC*`), business rules (`BR-*`), functional requirements (`FR-*`) and non-functional requirements (`NFR-*`), and summarizes the important revisions and resolved inconsistencies (Exercise Sheet 2, Task 10).

**Sources of the traces:** [`../models/goal-model.md`](../models/goal-model.md), [`../models/use-case-diagram.md`](../models/use-case-diagram.md), [`../models/domain-model.md`](../models/domain-model.md) (business rules), [`../requirements/functional.md`](../requirements/functional.md), [`../requirements/non-functional.md`](../requirements/non-functional.md).

## 1. Traceability Matrix

### 1.1 Goals → Use Cases → Requirements

| Goal / Quality Goal | Use Case(s) | Functional Requirements | Non-Functional Requirements | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **G1** Enable Self-Guided Dance Practice | all | all | all | Root goal |
| **G2** Provide Corrective Movement Feedback | `UC1`, `UC2`, `UC4` – `UC6`, `UC10` | FR-41 and the FRs of `G2.1` – `G2.4` | NFR-18, NFR-31, NFR-33 – NFR-35 | AND-refined into `G2.1` – `G2.4` |
| **G2.1** Extract ReferencePoses from ReferenceVideo | `UC1`, `UC2` | FR-01, FR-02, FR-04 – FR-15, FR-57 | NFR-07 – NFR-09, NFR-15, NFR-27 – NFR-30, NFR-44, NFR-51 | `BR-01`, `BR-06` – `BR-08` |
| **G2.2** Track & Normalize LearnerPose | `UC5`, `UC6`, `UC10` | FR-27 – FR-30, FR-37, FR-44, FR-60 | NFR-01, NFR-04 – NFR-06, NFR-13, NFR-17, NFR-20 – NFR-26, NFR-42, NFR-43, NFR-50 | Refined by `T1`, `T2`; `BR-05` |
| **G2.3** Compare Poses & Overlay Skeleton | `UC5`, `UC6`, `UC10` | FR-31, FR-39 – FR-40, FR-43, FR-58, FR-59, FR-64 | NFR-01, NFR-02, NFR-16, NFR-18, NFR-31, NFR-34 | `BR-02`, `BR-09` |
| **G2.4** Validate Camera Setup | `UC4` | FR-20 – FR-26 | NFR-11, NFR-12, NFR-30, NFR-32, NFR-50 | Added for `UC4` (`OI-02`) |
| **G3** Progress Through Dance Routine | `UC3`, `UC5`, `UC10` | FR-16 – FR-18, FR-56 | NFR-14, NFR-41 | OR-refined into the learning modes |
| **G3.1** Pose-by-Pose Progression | `UC5` | FR-11, FR-32 – FR-36, FR-38, FR-42, FR-55 | NFR-03, NFR-05, NFR-16 | `BR-03`, `BR-04`; default learning mode |
| **G3.2** Section Loop Practice | `UC10` | FR-61 – FR-65 | NFR-35, NFR-47, NFR-52 | Added after the survey (E13) |
| **G4** Operate Locally on One Laptop | `UC1`, `UC4`, `UC5`, `UC9`, `UC10` | FR-07, FR-19, FR-52, FR-53, FR-66 | NFR-27, NFR-28, NFR-37 – NFR-40, NFR-48 – NFR-51, NFR-53 | |
| **G5** Learner Controls Practice | `UC8`, `UC10` | FR-46 – FR-51, FR-65, FR-67 | NFR-10 | Added for `UC8` (`OI-01`) |
| **T1** Filter & Normalize Pose Landmarks | `UC5` | FR-29, FR-30 | NFR-17, NFR-20, NFR-23 | hurts `QG1`, helps `QG2` |
| **T2** Decouple Camera and Pose Estimation | – | – (architectural) | NFR-42, NFR-43 | helps `QG3` |
| **T3** Make Learning Modes Pluggable | `UC5`, `UC10` | FR-56 | NFR-41 | helps `QG3` |
| **QG1** Fast Feedback | `UC5`, `UC6` | FR-43 | NFR-01 – NFR-14 | Real-time defined without ms/fps values (E4) |
| **QG2** Robustness Against Tracking Noise | `UC2`, `UC4` – `UC6` | FR-29, FR-37, FR-44 | NFR-15 – NFR-29 | |
| **QG3** Easy Extensibility | – | FR-56 | NFR-41 – NFR-47 | Supported by `T2`, `T3` |
| **QG4** Privacy & Local Data Control | `UC1`, `UC4`, `UC5`, `UC9`, `UC10` | FR-52, FR-53, FR-66 | NFR-37 – NFR-40 | |
| **QG5** Easy to Use While Dancing | `UC4`, `UC5`, `UC8`, `UC10` | FR-40, FR-41, FR-46 – FR-51, FR-67 | NFR-30 – NFR-35, NFR-52, NFR-53 | Added after the survey |

### 1.2 Functional Requirements → Goals, Use Cases, Business Rules, NFRs

Generated from the `Trace` columns of `functional.md` (goals, use cases, business rules) and `non-functional.md` (NFRs that name the FR in their trace). Withdrawn requirements are kept with their ID.

| FR | Prio | Goals | Use cases | Business rules | NFRs |
| :--- | :---: | :--- | :--- | :--- | :--- |
| FR-01 | E | G2.1 | UC1 | – | NFR-30 |
| FR-02 | E | G2.1 | UC1 | – | NFR-47, NFR-51 |
| ~~FR-03~~ | – | withdrawn | – | – | – |
| FR-04 | E | G2.1 | UC1, UC3 | – | – |
| FR-05 | E | G2.1 | UC1 | – | NFR-29 |
| FR-06 | C | G2.1 | UC1 | BR-08 | NFR-29 |
| FR-07 | E | G4 | UC1 | – | NFR-27 |
| FR-08 | E | G2.1 | UC1, UC2 | – | NFR-07, NFR-44 |
| FR-09 | E | G2.1 | UC2 | – | NFR-07, NFR-44 |
| FR-10 | E | G2.1 | UC2 | BR-01 | NFR-07, NFR-15, NFR-44 |
| FR-11 | E | G3.1 | UC2 | BR-06 | NFR-15, NFR-44 |
| FR-12 | C | G2.1 | UC2 | – | NFR-08, NFR-44 |
| FR-13 | C | G2.1 | UC2 | – | NFR-09, NFR-27, NFR-44 |
| FR-14 | E | G2.1 | UC2 | BR-06 | NFR-27, NFR-29, NFR-44, NFR-47 |
| FR-15 | E | G2.1 | UC2, UC3 | – | NFR-07, NFR-27, NFR-28, NFR-44 |
| FR-16 | E | G3 | UC3 | – | NFR-14, NFR-30 |
| FR-17 | E | G3 | UC3 | – | NFR-30 |
| FR-18 | E | G3 | UC1, UC3 | – | NFR-30 |
| FR-19 | C | G4 | UC9 | – | NFR-28, NFR-40 |
| FR-20 | E | G2.4 | UC4 | – | NFR-30, NFR-42, NFR-43, NFR-50 |
| FR-21 | E | G2.4 | UC4 | – | NFR-30 |
| FR-22 | E | G2.4 | UC4 | BR-05 | NFR-11, NFR-30, NFR-32, NFR-47 |
| FR-23 | C | G2.4 | UC4 | – | NFR-30, NFR-32, NFR-33 |
| FR-24 | E | G2.4 | UC4 | – | NFR-12, NFR-38 |
| FR-25 | C | G2.4 | UC4, UC5 | – | – |
| FR-26 | E | G2.4 | UC4 | – | – |
| FR-27 | E | G2.2 | UC5, UC10 | – | NFR-01, NFR-04 – NFR-06, NFR-13, NFR-25, NFR-42, NFR-43, NFR-46, NFR-50 |
| FR-28 | E | G2.2 | UC5, UC10 | – | NFR-01, NFR-04, NFR-05, NFR-13, NFR-42, NFR-44, NFR-46 |
| FR-29 | E | G2.2, QG2, T1 | UC5 | – | NFR-01, NFR-13, NFR-17, NFR-20, NFR-23, NFR-45, NFR-46 |
| FR-30 | E | G2.2, T1 | UC5 | – | NFR-01, NFR-13, NFR-17, NFR-45, NFR-46 |
| FR-31 | E | G2.3 | UC5, UC10 | – | NFR-01, NFR-13, NFR-46 |
| FR-32 | E | G3.1 | UC5 | – | NFR-03 |
| FR-33 | E | G3.1 | UC5 | – | NFR-03 |
| FR-34 | E | G3.1 | UC5 | BR-03, BR-04 | NFR-03, NFR-05, NFR-16, NFR-47 |
| FR-35 | E | G3.1 | UC5 | – | NFR-35 |
| FR-36 | E | G3.1 | UC3, UC5 | – | NFR-35 |
| FR-37 | E | G2.2, QG2 | UC5 | BR-05 | NFR-21 – NFR-24 |
| FR-38 | E | G3.1 | UC5 | – | – |
| FR-39 | E | G2.3 | UC5, UC6 | – | NFR-01, NFR-16, NFR-45, NFR-46 |
| FR-40 | E | G2.3 | UC6 | – | NFR-01, NFR-18, NFR-31, NFR-33, NFR-34 |
| FR-41 | C | G2 | UC6 | – | NFR-18, NFR-31, NFR-33 – NFR-35 |
| FR-42 | E | G3.1 | UC6 | BR-02 | NFR-16, NFR-45, NFR-47 |
| FR-43 | E | G2.3, QG1 | UC6 | – | NFR-01, NFR-02, NFR-04 – NFR-06 |
| FR-44 | E | G2.2, QG2 | UC6 | BR-05 | NFR-20 – NFR-22 |
| ~~FR-45~~ | – | withdrawn | – | – | – |
| FR-46 | E | G5 | UC8 | – | NFR-10 |
| FR-47 | E | G5 | UC8 | – | NFR-10 |
| FR-48 | C | G5 | UC8 | BR-04 | NFR-10 |
| FR-49 | C | G5 | UC8 | – | NFR-10 |
| FR-50 | E | G5 | UC3, UC8 | – | NFR-10 |
| FR-51 | E | G5 | UC5, UC8 | BR-03 | – |
| FR-52 | E | G4, QG4 | UC5, UC10 | – | NFR-37, NFR-38 |
| FR-53 | E | G4, QG4 | UC5, UC10 | – | NFR-39 |
| ~~FR-54~~ | – | withdrawn | – | – | – |
| FR-55 | E | G3.1 | UC5 | – | NFR-41 |
| FR-56 | C | G3, T3 | UC5, UC10 | – | NFR-41 |
| FR-57 | E | G2.1 | UC1 | BR-07 | NFR-29, NFR-47, NFR-51 |
| FR-58 | C | G2.3 | UC4, UC5 | – | – |
| FR-59 | C | G2.3 | UC5, UC6 | BR-09 | NFR-18 |
| FR-60 | E | G2.2 | UC5, UC10 | – | NFR-26 |
| FR-61 | C | G3.2 | UC10 | – | NFR-41 |
| FR-62 | C | G3.2 | UC10 | – | NFR-41, NFR-47 |
| FR-63 | C | G3.2 | UC10 | – | NFR-41 |
| FR-64 | C | G2.3, G3.2 | UC10 | BR-02 | NFR-35, NFR-41, NFR-47, NFR-52 |
| FR-65 | C | G3.2, G5 | UC10 | – | NFR-41 |
| FR-66 | C | G4, QG4 | UC4 | – | – |
| FR-67 | C | G5, QG5 | UC8 | – | – |

### 1.3 Coverage Check

Checked with a script over the trace columns on 2026-12-10:

| Check | Result |
| :--- | :--- |
| Every active FR traces to at least one goal | yes (64 of 64) |
| Every active FR traces to at least one use case | yes (64 of 64) |
| Every use case (except removed `UC7`) is covered by FRs | yes (`UC1` – `UC6`, `UC8` – `UC10`) |
| Every goal and task has a use case or requirement | yes; `T2` is architectural and covered only by NFRs |
| Every active NFR traces to an FR, a goal or a quality goal | yes (51 of 51) |
| No trace points to a withdrawn or unknown ID | yes |
| FRs without a dedicated NFR | FR-04, FR-25, FR-26, FR-38, FR-51, FR-58, FR-66, FR-67: simple behaviour that is verified by its own test or demonstration (column `V` in `functional.md`) |

**Totals:** 67 FR IDs (64 active, 3 withdrawn: FR-03, FR-45, FR-54), 53 NFR IDs (51 active, 2 withdrawn: NFR-19, NFR-36), 10 use case IDs (9 active, `UC7` removed), 9 business rules.

---

## 2. Summary of Important Revisions & Resolved Inconsistencies (Changelog)

- **Task 1 (AI Usage Plan):** Planned AI use per task recorded; the actual use and the verification are documented in [`../ai-usage/ai-usage-statement.md`](../ai-usage/ai-usage-statement.md).
- **Task 2 (Stakeholders):** `SH-04` renamed to Dance Instructor and `SH-05` to Course Supervisor (E1e). Descriptions, rating rationale and conflicts `SC-01` – `SC-07` added. Influence of `SH-05` raised from 3.3 to 4.5 and of `SH-04` lowered from 3.5 to 2.5: the supervisor decides on acceptance, the instructor is only consulted.
- **Task 3 (Requirements Sources):** `RS-07` updated for local-only import (E2); the validation survey added as source `RS-13`; review note on `RS-04` (Just Dance) resolved.
- **Task 4 (Domain Model):** Terminology unified (E1b, E1c): `Routine` → `DanceRoutine`, `ReferencePoseFile` → `ReferencePoseSequence`, `KeyPose` removed. `timing` removed (E3). Added `Camera`/`CameraFrame` definitions, `Section`, `LearningMode`, `BodySide`, `Severity`, keypoint confidence and the business rules `BR-01` – `BR-09`.
- **Task 5 (Goal Model):** Redrawn in draw.io. `G2.4` (for `UC4`) and `G5` (for `UC8`) added, `G3.2` made concrete as Section Loop (E13), `T2`/`T3` renamed (E11), `QG5` added.
- **Task 6 (Use Case Model):** Redrawn in draw.io. Actor "User" → Learner (E1a), "Video Platform" removed (E2), `UC7` removed (E3), `UC9` Delete Dance Routine and `UC10` Practice Section in Loop added, Webcam added as secondary actor. Specifications of `UC1` and `UC5` aligned with the FRs (e.g. the multi-person check now warns as in `FR-06`; `UC5` ends with the choice of `FR-36`), `UC6` specified.
- **Task 7 (Functional Requirements):** `FR-03`, `FR-45`, `FR-54` withdrawn (E2, E3). New `FR-57` – `FR-67` (video length, mirroring, camera disconnect, Section Loop, privacy notice, keyboard and presenter remote). `FR-04`, `FR-10`, `FR-34`, `FR-40`, `FR-43`, `FR-44`, `FR-48`, `FR-50`, `FR-56` clarified. Open issues `OI-01` – `OI-07` resolved. Review check marks and comments removed.
- **Task 8 (Non-Functional Requirements):** First version had 29 NFRs; requirements with several criteria were split into `NFR-01` – `NFR-51` (mapping in `non-functional.md`, section 5). The development context `OC-3` was replaced by a specific context per NFR, and `NFR-14` reduced from 50 to 20 Dance Routines (version 4 of the NFR list, E10). Real-time NFRs reformulated without estimated values (E4). ISO/IEC 25010 selection table added. `NFR-52` and `NFR-53` added after the survey. Gaps `NG-01` – `NG-05` resolved. Design pattern names removed (E11). After the team review of version 4: "key pose" replaced by ReferencePose in `NFR-15`, `NFR-36` moved to the functional requirements as `FR-67`, verification of `NFR-41` based on the Section Loop mode instead of a dummy mode.
- **Task 9 (Verification & Validation):** Online survey with 30 dancers evaluated; it led to E13, E14, `QG5`, `NFR-53` and Linux in `NFR-48`. Checks and remaining assumptions documented.
- **Task 10 (Artifact Synchronization):** Terminology synchronized across all artifacts (E1a – E1e); this matrix rebuilt from the trace columns; decision log below.
- **Task 11 (Deliverables):** Editable diagram sources (`.drawio`) added for all three models; consolidated `requirements-specification.pdf` built from the Markdown files.

### Decision Log

Decisions taken to resolve inconsistencies between the artifacts or to react to validation results.

| ID | Decision | Reason | Affected artifacts |
| :--- | :--- | :--- | :--- |
| **E1a** | The person practising is called **Learner** everywhere. | The use case diagram used "User", all other artifacts "Learner" (`OI-05`). | Use case diagram, `functional.md`, sources, V&V report, NFR usability tests |
| **E1b** | The choreography the Learner imports, names, selects and practises is called **Dance Routine** (class `DanceRoutine`). The ordered sequence of at least 2 ReferencePoses that the system extracts from its ReferenceVideo is called **ReferencePoseSequence**. A Dance Routine has exactly one ReferencePoseSequence. Replaces "Routine", "ReferencePoseFile", "Dance" and "dance routine". *Revised after feedback from Aylina: the first version merged both into "Dance Routine".* | Four different names were used for two concepts: the choreography and the extracted pose data. "File" describes storage, not a domain concept. | `functional.md`, `non-functional.md`, domain model, goal model, use case model and specifications, README |
| **E1c** | Only the term **ReferencePose** is used: the characteristic poses (key poses) the system extracts from the ReferenceVideo and the Learner has to reproduce. The class `KeyPose` is removed. | The domain model distinguished ReferencePose and KeyPose, while the FRs used ReferencePose for key poses; only key poses are stored (`FR-10`). | Domain model, goal model, use case model, `functional.md`, `non-functional.md` |
| **E1d** | The way the Learner is guided through a Dance Routine is called **learning mode** (first release: Pose-by-Pose). `G3.2` is renamed to "Alternative Learning Modes" (later made concrete as Section Loop, E13). | "teaching method", "learning mode" and "learning strategy" were used for the same concept. | Domain model, goal model, `functional.md`, traceability matrix |
| **E1e** | Stakeholder `SH-04` is renamed to **Dance Instructor**, `SH-05` to **Course Supervisor**. | `SH-04` had the same name as the product ("Dance Teacher"); "Supervisor" alone was ambiguous. | Stakeholder table and matrix, V&V report |
| **E2** | **Import by URL is removed.** ReferenceVideos are imported from local files only. `FR-03` and `FR-54` are withdrawn (IDs are kept), the secondary actor "Video Platform" is removed. | `FR-03` was optional and never agreed on; the domain and goal models only describe uploaded videos; `G4` and assumption `A1` require local operation; downloading from video platforms usually violates their terms of use (`RS-07`). | `functional.md` (`FR-03`, `FR-05`, `FR-54`), `non-functional.md` (`NFR-29`, `NFR-37`, `NFR-38`), `UC1` specification, use case diagram, sources (`RS-07`), README |
| **E3** | **Timing feedback (`UC7`) is removed** and kept as future work. `FR-45` and `NFR-19` are withdrawn (IDs are kept), `timing` is removed from the domain model. | `UC7` was marked as uncertain ("Not sure if we implement it"), had no supporting goal (`OI-01`), and contradicts Pose-by-Pose progression: the Learner holds each pose until it is matched, so there is no rhythm to compare. | `functional.md` (`FR-45`, `OI-01`), `non-functional.md` (`NFR-19`), use case diagram, domain model, README |
| **E4** | **Real-time feedback is kept.** `NFR-01` – `NFR-05` define it from the Learner's view (usability test ratings) and by observable behaviour (no frame backlog, no missed poses) instead of estimated millisecond or fps values. | Live feedback is the core of Pose-by-Pose practice: the system must notice when a pose is matched. The speed of the pose model on the reference laptop is unknown, so estimated values would not be reliable; the new criteria stay measurable (`OI-03`). | `non-functional.md` (`NFR-01` – `NFR-05`, `NC-01`, `NG-05`), `functional.md` (`OI-03`), use case diagram note |
| **E4b** | **One camera only.** Multiple cameras or a smartphone as camera are future work. | All artifacts assume one laptop with one fixed camera (`G4`, `OC-1`, `NFR-50`); a smartphone camera would need network transfer, which `NFR-37` excludes. | README, goal model (scope) |
| **E5** | **Mirroring.** The camera view is mirrored by default (`FR-58`) and the comparison maps the Learner's left side to the reference dancer's right side by default (`FR-59`, `BR-09`); both can be switched off. Priority C. | Dancers usually learn facing a mirror or a video and imitate it mirror-inverted; competing apps offer a mirror mode (`RS-05`). Without a defined side mapping, "Left elbow does not match" (`FR-41`) is ambiguous. | `functional.md`, domain model (`BodySide`, `mirrored`), `UC5`, `UC6` |
| **E6** | **Hold duration** stays a functional rule (`FR-34`, `BR-03`) with the configurable default 0.5 s (`NFR-47`). | Answers the review comment on `FR-34`: the hold duration decides *when* the system advances (behaviour), so it is functional; the value is an assumption that is calibrated in the prototype. | `functional.md`, domain model |
| **E7** | **Maximum video length 3 min** everywhere: new `FR-57`, `NFR-51` and `NFR-07` changed from 5 min / 60 s, business rule `BR-07`. | The documents used 3 min (`OC-1`) and 5 min (`NFR-51`, `NG-03`). Short routines are the scope of the PIBA; 3 min also bounds the extraction time. | `functional.md`, `non-functional.md`, domain model |
| **E8** | **ReferencePose rule `BR-01`:** a ReferencePose is taken where the dancer briefly holds a pose (local minimum of joint motion below a threshold), at least 0.5 s apart, and at least every 2 s. All values `[A]`. | `FR-10` and `NFR-15` were not verifiable without a criterion (`OI-07`, `NG-04`). A motion pause matches how teachers split a choreography into counts and can be annotated by humans (`OC-2`). | Domain model, `functional.md` (`FR-10`), `non-functional.md` (`NFR-15`, `OC-2`) |
| **E9** | **Manual skip is allowed** as an explicit Learner action; it is the only exception to match-gated progression (`FR-34`, `FR-48`, `BR-04`). | `G3.1` said "advance only after a match", `UC8` allowed skipping (`OI-04`). Without skip, a pose that the tracking cannot recognise would block the whole practice. | `functional.md`, goal model, `UC5` |
| **E10** | **No separate development context `OC-3`.** Each maintainability and portability NFR names its own context (development, build, fixture file, team laptops); adopted from version 4 of the NFR list. | `OC-3` had been deleted, but `NFR-41` – `NFR-49` still referred to it, so their context was undefined. A specific context per NFR is clearer than one generic context. | `non-functional.md` |
| **E11** | **Neutral names for architectural tasks:** `T2` "Decouple Camera and Pose Estimation behind Own Interfaces", `T3` "Make Learning Modes Pluggable". No design pattern names in the requirements. | Requirements state *what* is needed; "Ports & Adapters" and "Strategy" are design decisions for Sheet 3. `T2` is now refined from `G2.2`. | Goal model, `functional.md`, `non-functional.md` |
| **E12** | **IEEE Std 830-1998** is the template of the consolidated specification. | Both FR and NFR lists already follow IEEE 830 (priorities, verification); one template keeps the document consistent. | `requirements-specification.pdf` |
| **E13** | **Section Loop is added as a second learning mode** with priority C (`UC10`, `G3.2`, `FR-56`, `FR-61` – `FR-65`, `NFR-52`). Pose-by-Pose stays the default learning mode with priority E; the live overlay stays. | Validation survey (n = 30): Section Loop was ranked first by 23 of 30 respondents (average rank 1.4, Pose-by-Pose 3.1), and 24 of 30 want feedback after each section rather than during the movement. Pose-by-Pose is kept as the core idea of the PIBA and because it is the simplest mode to verify. | Goal model, use case model, domain model (`Section`, `LearningMode`), `functional.md`, `non-functional.md`, V&V report |
| **E14** | **Solo only:** a ReferenceVideo must show exactly one dancer (`BR-08`, `FR-06`). Couple dances are practised one role at a time (only the leader or only the follower steps). | The survey shows that 29 of 30 respondents dance couple styles and 26 of 30 learn from class recordings with two dancers (`SC-04`). Tracking and comparing two dancers or selecting one dancer in a video would greatly increase the scope; practising one role alone is still useful. Two-dancer videos are future work and a documented limitation. | Domain model, goal model (scope), stakeholder table, V&V report, README |
