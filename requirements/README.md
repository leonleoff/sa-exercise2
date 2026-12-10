# Dance Teacher — Requirements Specification Deliverables

**Course:** Software Architecture Lab (WS 2026/27), University of Stuttgart  
**Team (Vienna):** Aylina Ashkenov, Leon Layer, Stevan Paunovic, Nils Kwiatkowski, Sohan Amarapilli, Tobias Kostorz  
**Deliverable:** Exercise Sheet 2 — Requirements Specification (due 11.12.2026 EOD)

## Project Overview

**Dance Teacher** is a local desktop practice assistant for solo dance learners. Using a fixed webcam with the learner's full body visible, the application overlays a tracked skeleton on the learner's camera image, compares joint relationships against ReferencePoses extracted from a reference dance video imported by the learner, and provides real-time corrective feedback with step-by-step (pose-by-pose) progression.

For the original project proposal, see [`../exercise-1-piba.pdf`](../exercise-1-piba.pdf).

### Scope Boundaries

- **In Scope:** Solo practice of short dance routines with a fixed camera and full body visible; local execution on a single laptop; ReferencePose extraction from reference videos imported by the learner; real-time skeleton overlay, pose comparison, and corrective feedback; pose-by-pose progression.
- **Out of Scope:** Machine-learning model training, partner dancing, multiple cameras or a smartphone as camera (future work), detailed grading of dance technique, importing videos by URL or from video platforms, and timing/rhythm feedback (future work).

## Folder Structure & Navigation

This folder follows the deliverable structure specified in Exercise Sheet 2 (Task 11):

| Path | Description | Status |
| :--- | :--- | :--- |
| `README.md` | Project overview, folder descriptions, and navigation instructions (this file). | Draft |
| `requirements-specification.pdf` | Consolidated requirements specification (IEEE Std. 830-1998) incorporating all finalized artifacts. | **TODO** (compile once individual artifacts are finalized) |
| `stakeholders/stakeholder-table.md` | Stakeholder descriptions, concerns, importance/influence ratings, and conflicts. | In Progress (descriptions & conflicts still TODO) |
| `stakeholders/stakeholder-matrix.pdf` | Importance vs. influence matrix plotting all stakeholders (`SH-01`–`SH-05`). | Draft |
| `sources/requirements-sources.md` | Identified requirements sources beyond stakeholders (`RS-01`–`RS-12`) with descriptions and relevance. | Draft (review note open) |
| `models/domain-model.md` | Conceptual domain model overview and glossary of domain concepts. | In Progress (missing glossary entries for `Camera` & `CameraFrame`) |
| `models/domain-model.pdf` / `.drawio` | UML conceptual class diagram (exported PDF and editable draw.io source). | Draft |
| `models/goal-model.md` | Goal model documentation with IDs (`G1`–`G4`, `T1`–`T3`, `QG1`–`QG4`), refinements, and contributions. | Draft |
| `models/goal-model.pdf` / `.svg` | Goal model diagram (exported PDF and SVG; **TODO:** add editable `goal-model.json` from piStar if available). | Draft |
| `models/use-case-diagram.md` | Use case overview (`UC1`–`UC8`) and links to diagram and detailed specifications. | In Progress |
| `models/use-case-diagram.pdf` / `.png` | UML use case diagram (exported PDF and PNG; **TODO:** add editable diagram source file if available). | Draft |
| `use-cases/use-case-specification-1.md` | Detailed textual specification for `UC1: Import Reference Dance Video`. | Draft |
| `use-cases/use-case-specification-2.md` | Detailed textual specification for `UC5: Practice Dance Routine Step-by-Step`. | Draft |
| `use-cases/use-case-specification-3.md` | Detailed textual specification for the 3rd main use case (`UC6: Receive Real-Time Pose Feedback`). | **TODO** |
| `requirements/functional.md` | Numbered functional requirements (`FR-01`–`FR-56`) following IEEE Std. 830-1998. | In Progress (review & open issues `OI-01`–`OI-07`) |
| `requirements/non-functional.md` | Numbered non-functional requirements (`NFR-01`–`NFR-29`) mapped to ISO/IEC 25010. | In Progress (review comments & gaps `NG-01`–`NG-05`) |
| `validation/verification-validation-report.md` | Verification and validation report, survey/interview results, findings, and assumptions. | **TODO** (survey link recorded) |
| `traceability/traceability-matrix.md` | Traceability matrix linking goals, use cases, FRs, and NFRs + revision changelog. | **TODO** |
| `ai-usage/ai-usage-statement.md` | AI usage plan and transparency statement documenting tools, models, purposes, and verification. | In Progress (add actual usage & verification log) |

## How to Navigate the Deliverables

> **Team Synchronization Reminder (from `Unbenanntes Dokument.docx`):** Use the same terminology throughout EVERY task. In some tasks, descriptions may be extended for comprehensibility, but the meaning of terms must NOT diverge.

1. Start with **`stakeholders/`** and **`sources/`** for the context, stakeholder concerns, and external constraints (`SH-*`, `RS-*`).
2. Review **`models/`** for the shared domain vocabulary (`domain-model.md`), system goals and quality goals (`goal-model.md`), and actor interactions (`use-case-diagram.md`).
3. Inspect **`use-cases/`** for detailed flows of the three main use cases.
4. Read **`requirements/functional.md`** and **`requirements/non-functional.md`** for the verifiable system requirements (`FR-*`, `NFR-*`).
5. Consult **`validation/`**, **`traceability/`**, and **`ai-usage/`** for validation evidence, cross-artifact traceability, revision history, and AI transparency documentation.
