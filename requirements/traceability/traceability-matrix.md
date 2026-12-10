# Traceability Matrix & Revision Changelog

> **TODO (Exercise Sheet 2, Task 10):** Maintain end-to-end traceability linking goals (`G*`, `QG*`, `T*`), use cases (`UC*`), functional requirements (`FR*`), and non-functional requirements (`NFR*`), and summarize important revisions and resolved inconsistencies.

## 1. Traceability Matrix

*TODO: Complete the consolidated traceability table below once all open issues (`OI-01`–`OI-07`, `NG-01`–`NG-05`) are resolved and synchronized across artifacts. Partial backward traceability tables are currently drafted in `requirements/functional.md` (Section 3) and `requirements/non-functional.md` (Section 3).*

| Goal / Quality Goal | Use Case(s) | Functional Requirements (`FR-*`) | Non-Functional Requirements (`NFR-*`) | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **G1** Enable Self-Guided Dance Practice | `UC1`–`UC8` | All | All | Root goal |
| **G2.1** Extract ReferencePoses from ReferenceVideo | `UC1`, `UC2` | *TODO* | *TODO* | |
| **G2.2** Track & Normalize LearnerPose | `UC4`, `UC5` | *TODO* | *TODO* | |
| **G2.3** Compare Poses & Overlay Skeleton | `UC5`, `UC6` | *TODO* | *TODO* | |
| **G3.1** Pose-by-Pose Progression | `UC3`, `UC5`, `UC8` | *TODO* | *TODO* | |
| **G3.2** Alternative Learning Modes | — | *TODO* | *TODO* | |
| **G4** Operate Locally on One Laptop | `UC1`, `UC3`, `UC5` | *TODO* | *TODO* | |
| **QG1** Fast Feedback | `UC5`, `UC6` | *TODO* | *TODO* | |
| **QG2** Robustness Against Tracking Noise | `UC2`, `UC4`, `UC5`, `UC6` | *TODO* | *TODO* | |
| **QG3** Easy Extensibility | — | *TODO* | *TODO* | Supported by `T2`, `T3` |
| **QG4** Privacy & Local Data Control | `UC1`, `UC3`, `UC5` | *TODO* | *TODO* | |

---

## 2. Summary of Important Revisions & Resolved Inconsistencies (Changelog)

Any changes made after going through the tasks to resolve inconsistencies are recorded here.

- **Task 1 (AI Usage Plan):** *TODO*
- **Task 2 (Stakeholders):** *TODO*
- **Task 3 (Requirements Sources):** *TODO*
- **Task 4 (Domain Model):** *TODO*
- **Task 5 (Goal Model):** *TODO*
- **Task 6 (Use Case Model):** *TODO*
- **Task 7 (Functional Requirements):** *TODO*
- **Task 8 (Non-Functional Requirements):**
  - Deleted `OC-3`: *"Development and build. Source code, CI and a second team member's laptop."*
- **Task 9 (Verification & Validation):** *TODO*
- **Task 10 (Artifact Synchronization):** Terminology synchronized across all artifacts, see decision log below (E1).

### Decision Log

Decisions taken to resolve inconsistencies between the artifacts. Diagrams are updated to these decisions in a separate revision (see TODO notes in the `models/` files).

| ID | Decision | Reason | Affected artifacts |
| :--- | :--- | :--- | :--- |
| **E1a** | The person practising is called **Learner** everywhere. | The use case diagram used "User", all other artifacts "Learner" (`OI-05`). | Use case diagram, `functional.md`, sources, V&V report, NFR usability tests |
| **E1b** | The choreography the Learner imports, names, selects and practises is called **Dance Routine** (class `DanceRoutine`). The ordered sequence of at least 2 ReferencePoses that the system extracts from its ReferenceVideo is called **ReferencePoseSequence**. A Dance Routine has exactly one ReferencePoseSequence. Replaces "Routine", "ReferencePoseFile", "Dance" and "dance routine". *Revised after feedback from Aylina: the first version merged both into "Dance Routine".* | Four different names were used for two concepts: the choreography and the extracted pose data. "File" describes storage, not a domain concept. | `functional.md`, `non-functional.md`, domain model, goal model, use case model and specifications, README |
| **E1c** | Only the term **ReferencePose** is used: the characteristic poses (key poses) the system extracts from the ReferenceVideo and the Learner has to reproduce. The class `KeyPose` is removed. | The domain model distinguished ReferencePose and KeyPose, while the FRs used ReferencePose for key poses; only key poses are stored (`FR-10`). | Domain model, goal model, use case model, `functional.md`, `non-functional.md` |
| **E1d** | The way the Learner is guided through a Dance Routine is called **learning mode** (first release: Pose-by-Pose). `G3.2` is renamed to "Alternative Learning Modes". | "teaching method", "learning mode" and "learning strategy" were used for the same concept. | Domain model, goal model, `functional.md`, traceability matrix |
| **E1e** | Stakeholder `SH-04` is renamed to **Dance Instructor**, `SH-05` to **Course Supervisor**. | `SH-04` had the same name as the product ("Dance Teacher"); "Supervisor" alone was ambiguous. | Stakeholder table and matrix, V&V report |
| **E2** | **Import by URL is removed.** ReferenceVideos are imported from local files only. `FR-03` and `FR-54` are withdrawn (IDs are kept), the secondary actor "Video Platform" is removed. | `FR-03` was optional and never agreed on; the domain and goal models only describe uploaded videos; `G4` and assumption `A1` require local operation; downloading from video platforms usually violates their terms of use (`RS-07`). | `functional.md` (`FR-03`, `FR-05`, `FR-54`), `non-functional.md` (`NFR-29`, `NFR-37`, `NFR-38`), `UC1` specification, use case diagram, sources (`RS-07`), README |
| **E3** | **Timing feedback (`UC7`) is removed** and kept as future work. `FR-45` and `NFR-19` are withdrawn (IDs are kept), `timing` is removed from the domain model. | `UC7` was marked as uncertain ("Not sure if we implement it"), had no supporting goal (`OI-01`), and contradicts Pose-by-Pose progression: the Learner holds each pose until it is matched, so there is no rhythm to compare. | `functional.md` (`FR-45`, `OI-01`), `non-functional.md` (`NFR-19`), use case diagram, domain model, README |
| **E4** | **Real-time feedback is kept.** `NFR-01` – `NFR-05` define it from the Learner's view (usability test ratings) and by observable behaviour (no frame backlog, no missed poses) instead of estimated millisecond or fps values. | Live feedback is the core of Pose-by-Pose practice: the system must notice when a pose is matched. The speed of the pose model on the reference laptop is unknown, so estimated values would not be reliable; the new criteria stay measurable (`OI-03`). | `non-functional.md` (`NFR-01` – `NFR-05`, `NC-01`, `NG-05`), `functional.md` (`OI-03`), use case diagram note |
| **E4b** | **One camera only.** Multiple cameras or a smartphone as camera are future work. | All artifacts assume one laptop with one fixed camera (`G4`, `OC-1`, `NFR-50`); a smartphone camera would need network transfer, which `NFR-37` excludes. | README, goal model (scope) |

### Team Synchronization Reminder (from `Unbenanntes Dokument.docx`)
- **TO DO:** Use the same terminology throughout EVERY task. In some tasks, descriptions may be extended for the sake of comprehensibility, but the meaning of terms should NOT diverge.
