# Stakeholder Table

## 1. Rating Scales

Each stakeholder is rated on two axes from 1 (low) to 5 (high). The values were agreed in the team; the matrix is shown in [`stakeholder-matrix.pdf`](stakeholder-matrix.pdf) (editable source: [`stakeholder-matrix.drawio`](stakeholder-matrix.drawio)).

- **Importance:** how much the success of the product depends on meeting the stakeholder's concerns.
- **Influence:** how much power the stakeholder has over scope, requirements and acceptance of the project.

## 2. Stakeholders

| ID | Stakeholder | Description | Concerns | Importance | Influence | Strategy |
| :--- | :--- | :--- | :--- | :---: | :---: | :--- |
| **SH-01** | Developer Team | The six students of Team Vienna who specify, design and build the system in the Software Architecture Lab. | Feasible scope for one term on ordinary laptops without GPU; clear and verifiable requirements; an architecture with interesting decisions; delivery by Jan 2027. | 2.0 | 4.9 | Keep satisfied: decides on feasibility and trade-offs. |
| **SH-02** | Dance Creator | Choreographers, dance teachers and content creators whose videos (tutorials, class recordings) Learners import as ReferenceVideos. Not directly involved. | Copyright of the choreography and the video (`RS-07`); no redistribution, upload or sharing of their videos; private use only. | 2.0 | 2.0 | Monitor: protected by local-only storage and no sharing (`G4`, decision E2). |
| **SH-03** | Learner | Hobby dancer who practises short routines alone at home in front of a laptop, without an instructor. In the survey mainly couple dancers (Bachata, Salsa, Forró) who learn from class recordings. Primary actor. | Fast and understandable feedback; corrections without false alarms; practising a section in a loop; easy import and setup (installer, at most 10 min); camera images never leave the computer. | 4.4 | 2.5 | Keep informed and involve: validated with the survey (n = 30) and later usability tests. |
| **SH-04** | Dance Instructor (validator) | Experienced dance teacher consulted as domain expert during validation (6 survey respondents teach). Does not use the system daily. | Pedagogically sound feedback; ReferencePoses that capture the important moments of the choreography; no misleading corrections that teach a wrong movement. | 2.7 | 2.5 | Consult: asked in the survey and for the evaluation of the ReferencePose rule (`BR-01`, `NFR-15`). |
| **SH-05** | Course Supervisor | Lab instructor and tutors who set the exercise sheets and grade the deliverables and the final presentation. | Complete, unambiguous and traceable requirements (IEEE 830); documented decisions; validation evidence; no design decisions in the requirements; transparent AI use. | 3.4 | 4.5 | Manage closely: decides on acceptance; aligned through the exercise sheets and reviews. |

**Prioritization.** By importance: `SH-03` > `SH-05` > `SH-04` > `SH-01` = `SH-02`. When concerns conflict, the Learner's needs decide product questions, and the Course Supervisor's criteria decide questions about the deliverables.

**Rationale for the ratings.**

- `SH-03` (4.4 / 2.5): without solving the Learner's self-correction problem the product has no value; a single Learner has little direct control over the project.
- `SH-05` (3.4 / 4.5): sets the grading criteria and the scope of the deliverables, so the influence is higher than that of any other stakeholder except the team.
- `SH-04` (2.7 / 2.5): shapes whether feedback and ReferencePoses are credible, but is only consulted and has no formal power.
- `SH-01` (2.0 / 4.9): the product is built for Learners, not for the team, but the team decides on design and implementation.
- `SH-02` (2.0 / 2.0): indirect stakeholder; copyright constrains storage and sharing, but creators do not take part in the project.

**Note on bystanders.** Household members can appear in the camera image by accident. They are not a separate stakeholder because they do not interact with the system; they are protected by the same measures as the Learner (local processing only, no stored camera images, `FR-52`, `FR-53`).

## 3. Potential Conflicts Between Stakeholder Concerns

| ID | Stakeholders | Conflicting concerns | Resolution |
| :--- | :--- | :--- | :--- |
| **SC-01** | `SH-03` vs. `SH-04` | **Fast live feedback** (`QG1`) vs. **accurate, noise-free corrections** (`QG2`). Strong smoothing avoids false corrections but makes the overlay lag. | Smoothing strength is set in the prototype so that both `NFR-01` and `NFR-20` are met (`NC-01`); body parts with low confidence get no correction (`FR-44`). |
| **SC-02** | `SH-03` vs. `SH-02` | **Convenient import**, also directly from video platforms, vs. **copyright and terms of use** of the creators. | Import from local files only (decision E2); no sharing or upload; the Learner is responsible for the rights to the video (assumption `A2`). |
| **SC-03** | `SH-03` vs. `SH-01` | **Many devices and modes**: in the survey 24 of 30 also want to use a phone, and Section Loop was ranked first. The team has limited time and CPU-only laptops. | Laptop with one camera only (decision E4b); Section Loop as second learning mode with priority C (decision E13); phone and tablet are future work. |
| **SC-04** | `SH-03` vs. `SH-01` | **Couple dances**: 29 of 30 respondents dance couple styles, and 26 learn from class recordings, which usually show two dancers. Tracking and comparing two dancers is much harder. | Solo only: a ReferenceVideo must show exactly one dancer, and the Learner practises one role (leader or follower steps) at a time (decision E14, `BR-08`). Documented as limitation and future work. |
| **SC-05** | `SH-03` (privacy) vs. `SH-03` (features) | **Camera images never leave the computer** (20 of 30 rated this 4 or 5) vs. the wish to **record a full run and replay it** (ranked second of four modes in the survey). | No camera image is stored in the first release (`FR-53`, `NFR-39`); recording and replay are future work and would need an explicit opt-in. |
| **SC-06** | `SH-05` vs. `SH-01` | **Complete documentation, traceability and validation** vs. **limited time** before the implementation phase. | Markdown files are the single source and are compiled into `requirements-specification.pdf`; assumptions are marked `[A]` instead of being validated all at once. |
| **SC-07** | `SH-03` vs. `SH-01` | **Installation from an app store or installer only** (10 of 30 respondents) vs. a small team that builds from source on three operating systems. | Installer as conditional requirement (`NFR-53`, priority C); build from source for the team (`NFR-49`). |
