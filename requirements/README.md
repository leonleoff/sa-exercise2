# Dance Teacher — Requirements Specification Deliverables

**Course:** Software Architecture Lab (WS 2026/27), University of Stuttgart  
**Team (Vienna):** Aylina Ashkenov, Leon Layer, Stevan Paunovic, Nils Kwiatkowski, Sohan Amarapilli, Tobias Kostorz  
**Deliverable:** Exercise Sheet 2 — Requirements Specification (due 11.12.2026 EOD)

## Project Overview

**Dance Teacher** is a local desktop practice assistant for solo dance learners. The Learner imports a short video of one dancer (the ReferenceVideo); the system extracts the characteristic poses (ReferencePoses) once and stores them as a Dance Routine. During practice a fixed webcam films the Learner's full body. The system overlays the tracked skeleton on the camera image, compares it with the ReferencePoses and gives real-time corrective feedback. Two learning modes are specified: **Pose-by-Pose** (default; advance after each matched pose) and **Section Loop** (a section is played in a loop and evaluated after each round). Everything runs locally on one laptop; camera images are never stored or sent.

The project idea is described in our PIBA submitted with Exercise Sheet 1 (source `RS-01`).

### Scope Boundaries

- **In Scope:** Solo practice of short dance routines (at most 3 min) with one fixed camera and the full body visible; local execution on a single laptop (Windows, macOS, Linux); import of local ReferenceVideos showing one dancer; ReferencePose extraction; real-time skeleton overlay, pose comparison and corrective feedback; the learning modes Pose-by-Pose and Section Loop; practice control by keyboard or presenter remote.
- **Out of Scope:** Machine-learning model training; dancing with a partner in front of the camera and reference videos with two or more dancers (couple dances are practised one role at a time); group dancing; phones, tablets or TVs as devices and multiple cameras (future work); importing videos by URL or from video platforms; sharing or cloud storage; recording and replaying the Learner; timing/rhythm feedback (future work); grading of dance technique.

## Folder Structure & Navigation

This folder follows the deliverable structure of Exercise Sheet 2 (Task 11). All Markdown files are the source of the consolidated PDF; both contain the same content.

| Path | Description |
| :--- | :--- |
| `README.md` | Project overview, folder descriptions and navigation (this file). |
| `requirements-specification.pdf` | Consolidated requirements specification following IEEE Std 830-1998, containing all artifacts below. |
| `stakeholders/stakeholder-table.md` | Stakeholders `SH-01` – `SH-05` with descriptions, concerns, ratings, prioritization and conflicts `SC-01` – `SC-07`. |
| `stakeholders/stakeholder-matrix.pdf` / `.drawio` | Importance/influence matrix of all stakeholders (export and editable draw.io source). |
| `sources/requirements-sources.md` | Requirements sources beyond stakeholders (`RS-01` – `RS-13`) with description and relevance. |
| `models/domain-model.md` | Glossary and business rules `BR-01` – `BR-09`. |
| `models/domain-model.pdf` / `.drawio` | UML conceptual class diagram (export and editable draw.io source). |
| `models/goal-model.md` | Goal model description: goals `G1` – `G5`, tasks `T1` – `T3`, quality goals `QG1` – `QG5`, refinements and contributions. |
| `models/goal-model.pdf` / `.svg` / `.drawio` | Goal model diagram in iStar 2.0 notation (exports and editable draw.io source). |
| `models/use-case-diagram.md` | Use cases `UC1` – `UC10` (`UC7` removed) with actors and links to the specifications. |
| `models/use-case-diagram.pdf` / `.png` / `.drawio` | UML use case diagram (exports and editable draw.io source). |
| `use-cases/use-case-specification-1.md` | Specification of `UC1` Import Reference Dance Video. |
| `use-cases/use-case-specification-2.md` | Specification of `UC5` Practice Dance Routine Step-by-Step. |
| `use-cases/use-case-specification-3.md` | Specification of `UC6` Receive Real-Time Pose Feedback. |
| `requirements/functional.md` | Functional requirements `FR-01` – `FR-67` (IEEE 830; 3 withdrawn IDs are kept). |
| `requirements/non-functional.md` | Non-functional requirements `NFR-01` – `NFR-53` with ISO/IEC 25010 selection, measurable criteria, operating context and verification (2 withdrawn IDs are kept). |
| `validation/verification-validation-report.md` | Verification checks, survey with 10 dancers, issues, validation results, validated information vs. assumptions. |
| `traceability/traceability-matrix.md` | Traceability goals ↔ use cases ↔ FRs ↔ NFRs, coverage check, changelog and decision log (`E1a` – `E14`). |
| `ai-usage/ai-usage-statement.md` | Planned and actual AI use, purposes and verification. |

## How to Navigate the Deliverables

1. Start with **`stakeholders/`** and **`sources/`** for the context, the stakeholder concerns and external constraints (`SH-*`, `RS-*`).
2. Read **`models/domain-model.md`** for the shared vocabulary and business rules, then **`goal-model.md`** for the goals and quality goals, and **`use-case-diagram.md`** for the interactions.
3. Read **`use-cases/`** for the detailed flows of the three main use cases.
4. Read **`requirements/functional.md`** and **`requirements/non-functional.md`** for the verifiable requirements (`FR-*`, `NFR-*`). Every requirement names the goals, use cases or business rules it comes from.
5. Use **`traceability/`** to follow a requirement back to its goal or forward to its NFRs, and to see why the artifacts changed (decision log).
6. **`validation/`** shows what was checked and what is still an assumption; **`ai-usage/`** shows where AI was used and how its output was verified.

**Conventions used in all files:** IDs are unique and never reused; withdrawn requirements stay in the lists with a note. Values marked `[A]` are assumptions and configurable defaults. Terms follow the glossary in `models/domain-model.md`.
